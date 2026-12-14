# service-yolo-vino

![](https://img.shields.io/github/license/open-horizon-services/service-yolo-vino)
![](https://img.shields.io/badge/architecture-arm%2C%20amd64-green)
![](https://img.shields.io/github/contributors/open-horizon-services/service-yolo-vino)

A YOLOv3 object-detection plugin service using Intel OpenVINO. The Flask
application in `openvinoyolo.py` pulls an image from a camera service,
runs OpenVINO inference (default plugin `MYRIAD`, i.e. a Movidius/Myriad
VPU), draws bounding boxes and labels on the image, and returns the
annotated image (base64) plus detection details as JSON from its
`GET /detect` endpoint on port 80.

The shields above reflect this repository as-is: the license shield
matches the Apache-2.0 `LICENSE` file, and the architecture shield lists
`arm` and `amd64`, matching `Dockerfile.arm` (balenalib Raspberry Pi 3
base) and `Dockerfile.amd64` (Ubuntu 18.04 base) respectively.

## Description

`service.json` describes this service as "A yolo plugin using openvino":
url `$SERVICE_NAME` (Makefile default `openvino`), version `1.1.0`,
`sharable: singleton`, deployed privileged with `/dev:/dev` passed
through so it can reach VPU hardware. It declares one required service,
`restcam` (same org, any version from `0.0.0`, same architecture), and
one user input, `OPENVINO_PLUGIN` (default `MYRIAD`). The container
entrypoint in both Dockerfiles sources the OpenVINO `setupvars.sh` and
runs `python3 /openvinoyolo.py` with the bundled
`openvino-yolo-v3.xml`/`.bin`/`.labels` model files.

## Prerequisites

**Docker** and, for the default `MYRIAD` plugin, **Movidius/Myriad VPU
hardware** (the Makefile and service definition run the container
privileged with `/dev:/dev`). Without a VPU, set `OPENVINO_PLUGIN` to a
plugin your host supports (the code's own fallback when the variable is
unset or empty is `CPU`).

**The `restcam` service:** `service.json` lists `restcam` under
`requiredServices`, and `make test` fetches an image through it. This
service does not itself capture images; it fetches the image URL you
pass to `/detect`.

**Parent-directory build context:** The `Makefile` starts with
`include ../../checks.mk` and derives `ARCH` from `../../helper -a`, so
plain `make` targets only work when this directory sits two levels
below a checkout that provides `checks.mk` and `helper` (as in the
parent examples tree these targets were written for). A standalone
clone of this repository alone does not provide those files.

**Management Hub and edge node (only for publishing/deploying with Open
Horizon):** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start)
or have access to an existing hub, and install the Open Horizon agent
(`hzn`) on the edge node, with `HZN_ORG_ID` set.

## Installation

Place this directory in the parent layout described above (so
`../../checks.mk` and `../../helper` resolve), set `DOCKER_HUB_ID` in
the `Makefile` if you push to your own account (default `ibmosquito`),
then build for the detected architecture:

```shell
make build
```

This builds `ibmosquito/openvino_ARCH:1.1.0` using `Dockerfile.amd64`
or `Dockerfile.arm` as appropriate.

## Usage

Run locally (privileged, host network, `/dev` passed through,
`OPENVINO_PLUGIN=MYRIAD`):

```shell
make run
```

Then ask it to detect objects in an image fetched from a URL. The
`url` query parameter is required (HTTP 400 `{"error": "URL not
provided."}` if missing); optional parameters are `user`/`password`
(basic auth for the image URL), `kind`, `thresh`, `hierthresh`, and
`nms`. The response JSON contains `detect.tool` (`openvino`),
`detect.date`, `detect.camtime`, `detect.time`, `detect.entities`
(per-class instances with confidence, center, width, and height), and
`detect.image` (the annotated image, base64-encoded):

```shell
curl "http://127.0.0.1:80/detect?url=http%3A%2F%2Flocalhost%3A8888%2F"
```

`make test` runs exactly that style of request — against
`http://127.0.0.1:80/detect` with a `localhost:8888` image URL, i.e. it
expects a restcam service to be reachable — decodes `detect.image` to
`./inferred.jpg`, and lists the result. `make dev` runs the same
container interactively with `/outside` mounted.

To publish and deploy through Open Horizon:

```shell
make publish-service   # hzn exchange service publish -f service.json --public=true
make publish-pattern   # hzn exchange pattern publish -f pattern.json
make agent-run         # hzn register --pattern "$HZN_ORG_ID/pattern-openvino"
make agent-stop        # hzn unregister -f
```

Note the `Makefile` has no `push` target and `publish-service` does not
push the image first; push `ibmosquito/openvino_ARCH:1.1.0` to your
registry yourself before publishing (`CONTAINER_CREDS` in the Makefile
is passed via `hzn ... -O` if your registry needs credentials).

## Advanced details

### Makefile targets

Cross-checked against the `Makefile` in this repository:

| Target | What it does |
| ------ | ------------ |
| `build` | Build `Dockerfile.ARCH` (checks Docker Hub ID first) |
| `run` | Create `mqtt-net`/`cam-net` if missing, run detached, privileged, `--network=host`, `/dev` passthrough |
| `dev` | Like `run`, but interactive shell with `/outside` mounted |
| `stop` | Remove the `openvino` container |
| `test` | `GET /detect` on port 80, decode `detect.image` into `./inferred.jpg` |
| `clean` | Remove the container and the image |
| `publish-service` | Publish `service.json` to the exchange, public |
| `publish-pattern` | Publish `pattern.json` to the exchange |
| `agent-run` | Register the node with `pattern-openvino` |
| `agent-stop` | Unregister the node (`hzn unregister -f`) |

### Runtime details

- Flask binds `0.0.0.0` on port 80 (`FLASK_PORT = 80` in
  `openvinoyolo.py`); `run`/`dev` use `--network=host`, so port 80 is
  the host's port 80.
- Detections below `MINIMUM_CONFIDENCE` (0.2) are omitted from the
  response and not outlined on the image.
- `service.json` user input `OPENVINO_PLUGIN` defaults to `MYRIAD`, and
  the Makefile `run`/`dev` targets pass `MYRIAD`; the code falls back
  to `CPU` only when the variable is unset or empty.
- Both Dockerfiles download the OpenVINO YOLOv3 model from an IBM Box
  link at build time and install OpenVINO 2020.4, so builds need
  network access and are tied to those pinned downloads.

## Authors

See [MAINTAINERS.md](MAINTAINERS.md):

| Name         | GitHub      | email                  |
| ------------ | ----------- | ---------------------- |
| Troy Fine    | t-fine      | troy.fine@ibm.com      |
| John Walicki | johnwalicki | walicki@us.ibm.com     |
