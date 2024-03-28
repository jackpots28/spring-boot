Spring Boot supports building OCI images with Maven and Gradle plugins.
This is accomplished through integration with [Cloud Native Buildpacks (CNB)](https://buildpacks.io/).
See the [Maven](https://docs.spring.io/spring-boot/docs/current/maven-plugin/reference/htmlsingle/#build-image) and [Gradle](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/#build-image) documentation for details.

Building images requires access to a Docker-compatible daemon over a socket or an HTTP(S) connection.
The daemon must be accessible by the build plugins running locally and by processes that run inside a CNB container
This page provides tips and additional information for setting up and troubleshooting the infrastructure required for building images. 


## Podman Support

### Podman Socket

### Podman Desktop


## Troubleshooting

### Pulling Builder and Run Images

The Spring Boot plugins will pull two images that are required to run buildpacks. 
By default, [Paketo](https://paketo.io/) builder and run images will be used. 
When the images are successfully pulled, the build plugins should show output similar to this:

```
 > Pulling builder image 'docker.io/paketobuildpacks/builder-jammy-base:latest' ..................................................
 > Pulled builder image 'docker.io/paketobuildpacks/builder-jammy-base@sha256:aeb263786ab12e5da2f634f1cdc79cac260da3a76cca106046a1746e93e4ce52'
 > Pulling run image 'docker.io/paketobuildpacks/run-jammy-base:latest' ..................................................
 > Pulled run image 'docker.io/paketobuildpacks/run-jammy-base@sha256:8431203470391fc58454b71bdb917f53c20f403892fbb447f4ea5265a8d7cf49'
```

If errors occur when pulling these images, try pulling them manually to ensure the Docker daemon is running properly.

With the Docker CLI: 
```
docker pull docker.io/paketobuildpacks/builder-jammy-base:latest
docker pull docker.io/paketobuildpacks/run-jammy-base:latest
```

With the Podman CLI: 
```
podman pull docker.io/paketobuildpacks/builder-jammy-base:latest
podman pull docker.io/paketobuildpacks/run-jammy-base:latest
```

### Testing with the `pack` CLI

The [`pack` CLI](https://buildpacks.io/docs/for-platform-operators/how-to/integrate-ci/pack/) can be used to build images using CNB.
It can be useful to try building images with `pack` instead of with the Spring Boot build plugins to diagnose problems with the local setup. 

Buildpacks can build images from source code or from a built jar or war file.
The Spring Boot plugins always provide jar or war contents to the builder, so the jar or war file should also be provided when testing for compatibility with `pack`. 

Given an a project named `myproject` built with Gradle, the `pack` command would be: 

```
pack build --builder paketobuildpacks/builder-jammy-base:latest --path build/libs/myproject-0.0.1-SNAPSHOT.jar myproject
```

If the project is built with Maven, the `pack` command would be: 

```
pack build --builder paketobuildpacks/builder-jammy-base:latest --path target/myproject-0.0.1-SNAPSHOT.jar myproject
```

The `pack build` command has [options](https://buildpacks.io/docs/for-platform-operators/how-to/integrate-ci/pack/cli/pack_build/) similar to those supported by the Spring Boot [Maven](https://docs.spring.io/spring-boot/docs/current/maven-plugin/reference/htmlsingle/#build-image.customization) and [Gradle](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/#build-image.customization) plugins. 

