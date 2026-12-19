# Writing a Crossplane Composition Function in Go

A composition function is a program Crossplane calls to decide what resources
to create for a composite resource (XR). This guide builds one in Go: an
`XApp` API that renders a Deployment and an optional Service.

Go is the right choice when your composition needs real logic — branching,
validation, lookup tables, computed values — and when you want unit tests.
For straightforward resource shaping, `function-go-templating` or KCL are
lighter weight.

---

## Prerequisites

- Go 1.21+
- Docker
- The `crossplane` CLI
- A cluster with Crossplane v2 installed (only needed to deploy, not to develop)

---

## 1. Scaffold the project

```bash
crossplane xpkg init function-xapp function-template-go
cd function-xapp
```

On older CLI versions the command is `crossplane beta xpkg init`.

The template gives you a working function. The smallest possible `RunFunction`
looks like this:

```go
func (f *Function) RunFunction(_ context.Context, req *fnv1.RunFunctionRequest) (*fnv1.RunFunctionResponse, error) {
	rsp := response.To(req, response.DefaultTTL)
	response.Normal(rsp, "Hello world!")
	return rsp, nil
}
```

---

## 2. Define the function input

`input/v1beta1/input.go` — this is what a Composition passes to your function.

```go
// +kubebuilder:object:root=true
type Input struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	// Registry prefix applied to image names.
	Registry string `json:"registry,omitempty"`

	// MaxReplicas caps what a tier can request.
	// +kubebuilder:default=10
	MaxReplicas int `json:"maxReplicas,omitempty"`
}
```

Generate deepcopy methods and the CRD:

```bash
go generate ./...
```

---

## 3. Implement the function

`fn.go`:

```go
package main

import (
	"context"

	appsv1 "k8s.io/api/apps/v1"
	corev1 "k8s.io/api/core/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/util/intstr"

	"github.com/crossplane/function-sdk-go/errors"
	"github.com/crossplane/function-sdk-go/logging"
	fnv1 "github.com/crossplane/function-sdk-go/proto/v1"
	"github.com/crossplane/function-sdk-go/request"
	"github.com/crossplane/function-sdk-go/resource"
	"github.com/crossplane/function-sdk-go/resource/composed"
	"github.com/crossplane/function-sdk-go/response"

	"github.com/example/function-xapp/input/v1beta1"
)

type Function struct {
	fnv1.UnimplementedFunctionRunnerServiceServer
	log logging.Logger
}

// replicasForTier is ordinary Go — testable without a cluster.
func replicasForTier(tier string, max int) (int32, error) {
	n, ok := map[string]int{"dev": 1, "staging": 2, "prod": 5}[tier]
	if !ok {
		return 0, errors.Errorf("unknown tier %q", tier)
	}
	if n > max {
		n = max
	}
	return int32(n), nil
}

func (f *Function) RunFunction(_ context.Context, req *fnv1.RunFunctionRequest) (*fnv1.RunFunctionResponse, error) {
	rsp := response.To(req, response.DefaultTTL)

	// --- Read the Composition's input -----------------------------------
	in := &v1beta1.Input{}
	if err := request.GetInput(req, in); err != nil {
		response.Fatal(rsp, errors.Wrapf(err, "cannot get input from %T", req))
		return rsp, nil
	}
	if in.MaxReplicas == 0 {
		in.MaxReplicas = 10
	}

	// --- Read the observed composite resource ---------------------------
	oxr, err := request.GetObservedCompositeResource(req)
	if err != nil {
		response.Fatal(rsp, errors.Wrap(err, "cannot get observed XR"))
		return rsp, nil
	}

	name := oxr.Resource.GetName()
	ns := oxr.Resource.GetNamespace()

	image, err := oxr.Resource.GetString("spec.image")
	if err != nil {
		response.Fatal(rsp, errors.Wrap(err, "spec.image is required"))
		return rsp, nil
	}
	if in.Registry != "" {
		image = in.Registry + "/" + image
	}

	tier, err := oxr.Resource.GetString("spec.tier")
	if err != nil {
		tier = "dev"
	}

	replicas, err := replicasForTier(tier, in.MaxReplicas)
	if err != nil {
		// Fatal stops the pipeline; use response.Warning to continue.
		response.Fatal(rsp, err)
		return rsp, nil
	}

	expose, err := oxr.Resource.GetBool("spec.expose")
	if err != nil {
		expose = false
	}

	// --- Build desired composed resources -------------------------------
	desired, err := request.GetDesiredComposedResources(req)
	if err != nil {
		response.Fatal(rsp, errors.Wrap(err, "cannot get desired resources"))
		return rsp, nil
	}

	labels := map[string]string{"app": name}

	dep := &appsv1.Deployment{
		TypeMeta:   metav1.TypeMeta{APIVersion: "apps/v1", Kind: "Deployment"},
		ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: ns},
		Spec: appsv1.DeploymentSpec{
			Replicas: &replicas,
			Selector: &metav1.LabelSelector{MatchLabels: labels},
			Template: corev1.PodTemplateSpec{
				ObjectMeta: metav1.ObjectMeta{Labels: labels},
				Spec: corev1.PodSpec{
					Containers: []corev1.Container{{
						Name:  "app",
						Image: image,
						Ports: []corev1.ContainerPort{{ContainerPort: 8080}},
					}},
				},
			},
		},
	}

	cd, err := composed.From(dep)
	if err != nil {
		response.Fatal(rsp, errors.Wrap(err, "cannot convert Deployment"))
		return rsp, nil
	}
	desired[resource.Name("deployment")] = &resource.DesiredComposed{Resource: cd}

	if expose {
		svc := &corev1.Service{
			TypeMeta:   metav1.TypeMeta{APIVersion: "v1", Kind: "Service"},
			ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: ns},
			Spec: corev1.ServiceSpec{
				Selector: labels,
				Ports: []corev1.ServicePort{{
					Port:       80,
					TargetPort: intstr.FromInt32(8080),
				}},
			},
		}
		cs, err := composed.From(svc)
		if err != nil {
			response.Fatal(rsp, errors.Wrap(err, "cannot convert Service"))
			return rsp, nil
		}
		desired[resource.Name("service")] = &resource.DesiredComposed{Resource: cs}
	}

	if err := response.SetDesiredComposedResources(rsp, desired); err != nil {
		response.Fatal(rsp, errors.Wrap(err, "cannot set desired resources"))
		return rsp, nil
	}

	// --- Write back to XR status ----------------------------------------
	dxr, err := request.GetDesiredCompositeResource(req)
	if err == nil {
		_ = dxr.Resource.SetInteger("status.replicas", int64(replicas))
		_ = dxr.Resource.SetString("status.image", image)
		_ = response.SetDesiredCompositeResource(rsp, dxr)
	}

	response.Normalf(rsp, "composed %d replicas for tier %q", replicas, tier)
	f.log.Info("rendered XApp", "name", name, "tier", tier)

	return rsp, nil
}
```

> **Determinism matters.** The function is called on every reconcile. Same
> request in, same response out. Never generate random names or read the clock.

---

## 4. Define the API (XRD)

```yaml
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: xapps.platform.example.org
spec:
  group: platform.example.org
  names:
    kind: XApp
    plural: xapps
  scope: Namespaced
  versions:
  - name: v1alpha1
    served: true
    referenceable: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              image:
                type: string
              tier:
                type: string
                enum: [dev, staging, prod]
                default: dev
              expose:
                type: boolean
                default: false
            required:
            - image
          status:
            type: object
            properties:
              replicas: { type: integer }
              image:    { type: string }
```

---

## 5. Wire the function into a Composition

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: xapp-go
spec:
  compositeTypeRef:
    apiVersion: platform.example.org/v1alpha1
    kind: XApp
  mode: Pipeline
  pipeline:
  - step: render
    functionRef:
      name: function-xapp
    input:
      apiVersion: template.fn.crossplane.io/v1beta1
      kind: Input
      registry: ghcr.io/example
      maxReplicas: 8
  - step: ready
    functionRef:
      name: function-auto-ready
```

---

## 6. Use it

```yaml
apiVersion: platform.example.org/v1alpha1
kind: XApp
metadata:
  name: web
  namespace: team-a
spec:
  image: nginx:1.27
  tier: prod
  expose: true
```

```bash
kubectl apply -f xapp.yaml
kubectl -n team-a get xapp web -o yaml
kubectl -n team-a get deployment,service -l app=web
```

---

## 7. Development loop

The best part of the Go SDK — render without a cluster:

```bash
go test ./...
crossplane render xr.yaml composition.yaml functions.yaml
```

`crossplane render` prints the composed resources to stdout. And because
`replicasForTier` is just a Go function, it takes an ordinary table-driven
test with no Kubernetes involved:

```go
func TestReplicasForTier(t *testing.T) {
	cases := []struct {
		tier    string
		max     int
		want    int32
		wantErr bool
	}{
		{"dev", 10, 1, false},
		{"prod", 10, 5, false},
		{"prod", 3, 3, false},   // capped
		{"bogus", 10, 0, true},
	}
	for _, c := range cases {
		got, err := replicasForTier(c.tier, c.max)
		if (err != nil) != c.wantErr {
			t.Errorf("tier %q: unexpected error state: %v", c.tier, err)
		}
		if got != c.want {
			t.Errorf("tier %q: got %d, want %d", c.tier, got, c.want)
		}
	}
}
```

---

## 8. Build and publish

```bash
docker build . --tag=runtime
crossplane xpkg build -f package --embed-runtime-image=runtime
crossplane xpkg push -f package/*.xpkg ghcr.io/example/function-xapp:v0.1.0
```

Install into the cluster:

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-xapp
spec:
  package: ghcr.io/example/function-xapp:v0.1.0
```

---

## Gotchas

**Import paths changed between releases.** Current docs use
`fnv1 "github.com/crossplane/function-sdk-go/proto/v1"`. Older v1.14-era
guides use `fnv1beta1` and `proto/v1beta1`. If code copied from a blog post
won't compile, this is usually why.

**`Fatal` vs `Warning`.** `response.Fatal` halts the pipeline and surfaces
the error on the XR. `response.Warning` records the problem and lets later
pipeline steps run. Pick deliberately.

**Always `return rsp, nil` after `Fatal`.** Returning a Go error instead
means Crossplane never sees your message.

**Resource names are stable identifiers.** The key in the `desired` map
(`resource.Name("deployment")`) ties a rendered object to its composed
resource across reconciles. Changing it orphans the old object.

---

## Go vs. the alternatives

| | Go | go-templating | KCL |
|---|---|---|---|
| Type safety | Compile-time | None | Schema checks |
| Unit testing | Native | Awkward | Built-in |
| Iteration speed | Build + push | Edit YAML | Edit YAML |
| Complex logic | Excellent | Painful | Good |
| Learning curve | Highest | Lowest | Medium |

Choose Go for genuine logic and testability. Choose templating or KCL when
you are mostly reshaping fields.

---

## References

- [Write a Composition Function in Go](https://docs.crossplane.io/latest/guides/write-a-composition-function-in-go/) — Crossplane docs
- [Compositions](https://docs.crossplane.io/latest/composition/compositions/) — Crossplane docs
- [function-template-go](https://github.com/crossplane/function-template-go) — project template
- [function-sdk-go](https://github.com/crossplane/function-sdk-go) — SDK reference

