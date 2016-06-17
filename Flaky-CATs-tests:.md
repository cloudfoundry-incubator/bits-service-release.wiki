Current setup:
```
default_timeout: 75
```

* ## apps
  - **Application Lifecycle pushing Context path [BeforeEach] makes another app available via same host and domain, but different path** (apps/lifecycle_test.go:130)

    count: 1

  - **emits crash events and reports as 'crashed' after enough crashes** (apps/crashing_test.go:49)

    count: 1

  - **Admin Buildpacks when the buildpack is not specified [It] runs the app only if the buildpack is detected** (apps/admin_buildpack_lifecycle_test.go:348)

    count: 2

  - ~~**Application Lifecycle pushing multiple instances [It] is able to start all instances** (apps/lifecycle_test.go:147)~~

    count: 2

  - **An application that's already been pushed [It] can be restarted and still come up** 
(apps/one_push_many_restarts_test.go:86)

      count: 2

  - **Changing an app's start command by using a Procfile [BeforeEach] detects the use of the start command in the 'web' process type** 
(apps/changing_start_command_test.go:104)

      count: 1

* ## routing
  - **Multiple App Ports when app has multiple ports mapped [It] should listen on multiple ports** 
(routing/multiple_app_ports_test.go:68)
    
      count: 2

* ## detect
  - **Buildpacks python [It] makes the app reachable via its bound route**
(detect/buildpacks_test.go:88)    

      count: 1