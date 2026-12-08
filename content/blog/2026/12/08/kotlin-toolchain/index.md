+++
author = "Mez Pahlan"
categories = ["android"]
title = "Kotlin Toolchain"
date = "2026-12-08T17:28:49Z"
tags = ["android", "programming"]
+++

After an adventure in building a Compose app using [Android Lightbuild][1], I decided to try the same thing with the
Kotlin Toolchain. Whilst it was a little harder to get going from nothing to a working app, it is really growing on me
at what it can do!

[1]: {{< relref "blog/2026/11/25/android-lightbuild" >}}

{{< figure figcaption="An app running on the Desktop (JVM), Firefox (WASM), and Android (Android)" >}}
{{< img src="jvm-web-android.png" >}}
{{< /figure >}}

<!--more-->

In my previous post about Android Lightbuild, my main concerns were about _why_ it existed in the first place. Taking a
step back perhaps the name gives me a clue. It's only really meant to build "lightweight" apps. And I can't fault it
there. It was really easy to set up and took the pain out of Gradle that isn't commensurate to the size / benefit of a
small simple app. However, I still maintain that this isn't insurmountable as evidenced by the millions (billions?) of
Android Engineers working with Gradle prior to Android Lightbuild and the fact that your favourite AI clanker (beep boop
beep) is _more_ than capable of working with Gradle. So again... why all this effort from Google just to build a "toy"
app? _meh_...

Anyways, in comparison [Kotlin Toolchain ][2] looks to solve a similar problem slightly differently and I think I like
it. I think I like it _a lot_!

[2]: https://kotlin-toolchain.org

# Kotlin Toolchain

Formally Project Amper, the Kotlin Toolchain is in an alpha stage at time of writing but is surprisingly good already.
It aims to be "a unified entry point to Kotlin", presumably in a way Gradle or Maven or Buck or Bazel can't? In [this
lovely non answer][3] on why they simply don't improve Gradle as this unified entry point, JetBrains says that:

> ... there is room to improve the project configuration experience and IDE support. With the Kotlin Toolchain, we want
> to show you our design and get your feedback, as it will help us to decide which direction to take the design.

[and on whether or not it is a new build tool][4]:

> The Kotlin Toolchain is a unified entry point into Kotlin with a focus on user experience and IDE support. It includes
> build tooling functionality as one of its core components.

So it seems to me that one of the main goals is user experience of the project configuration and IDE usage. Now, you
might be like me and think that the user experience is _already_ pretty good? But I suspect years and years of
developers shitting on Gradle (and hopefully Maven too) in the Kotlin Developer Surveys must have prompted them to look
at something like this.

[3]: https://kotlin-toolchain.org/latest/faq/#why-not-simply-improve-gradle
[4]: https://kotlin-toolchain.org/latest/faq/#is-the-kotlin-toolchain-a-brand-new-build-tool-from-jetbrains

# Setting Up And Converting From Lightbuild

I started my journey with Kotlin Toolchain by taking my Android Lightbuild project and attempting to convert it from
there. On reflection, maybe that wasn't the best way to do it, but it worked out. You can find the old Lightbuild
project in a branch named [mp/lightbuild][5] and compare it to the rest of the commits on `main` starting from after the
Initial Commit. Doing it this way I wanted to see how much I could convert between Lightbuild and Kotlin Toolchain given
that they both define things using YAML.

## Specifying The Modules Within The Project

Lightbuild (`project.lightbuild.yaml`):

```yaml
project:
  name: "Pods And Pods And Pods And Pods"

modules:
  - app
  - app-core

repositories:
  - google
  - mavenCentral

lightbuild:
  version: 0.0.30

build:
  java:
    version: 17
  kotlin:
    version: 2.3.20
```

Kotlin Toolchain (`project.yaml`):

```yaml
modules:
  - android
  - core
  - jvm
```

You can straight away see that Kotlin Toolchain is much simplified. Its version of the project definition is simply what
modules are included within the project and (not shown) what plugins should be defined (but not applied) across the
project. This is _somewhat_ similar to `settings.gradle.kts` if you are familiar with that. Android's Lightbuild
additionally allows the definition of a friendly name, and some common versions of the toolchain for Java and Kotlin.
The Kotlin Toolchain relies on [Templates][6] to achieve something similar, but we'll see more of that in the next
section.

[5]: https://github.com/mezpahlan/podsandpodsandpods/tree/mp/lightbuild
[6]: https://kotlin-toolchain.org/latest/user-guide/templates/

## Specifying A Module

In Android Lightbuild module files are called `lightbuild.yaml` and they look something like this:

```yaml
platform: android
type: application

android:
  namespace: "uk.co.mezpahlan.pods"
  compileSdk:
    version:
      release:
        apiLevel: 37
  minSdk:
    version:
      release:
        apiLevel: 24
  targetSdk:
    version:
      release:
        apiLevel: 37
  applicationId: "uk.co.mezpahlan.pods"
  versionCode: 1
  versionName: "1.0"
  dependencies:
    module:
      - //app-core
```

In Kotlin Toolchain they are called `module.yaml` and they look like this:

```yaml
product:
  type: android/app

apply:
  - //common.module-template.yaml

settings:
  compose:
    enabled: true
    version: 1.13.0
  android:
    namespace: uk.co.mezpahlan.pods
    applicationId: uk.co.mezpahlan.pods
    compileSdk:
      apiLevel: 37
      minorApiLevel: 1
    minSdk: 24

dependencies:
  - //core
  - $libs.androidx.activity.compose
  - $libs.androidx.app.compat
  - $libs.androidx.core
```

There's obviously some similarities between the two which made converting between Lightbuild and Kotlin Toolchain
easier. For example the `platform/type` / `project/type` seems similar enough, the settings from Android, and
the `dependencies` section is surprisingly similar too. As described earlier with Kotlin Toolchain there is also the
option to add some common configuration in the form of an applied Template. This helps if you want to specify common
aspects across modules which, in my opinion, become important when you start building larger and larger apps with
multiple modules. I kinda understand why Lightbuild hasn't (yet) got something similar - in the same way that it doesn't
(yet) have something to cater for external plugins - because it is meant to be for quick small projects. I think this is
where Kotlin Toolchain really shines for me. Yes, I want to be able to spin something up quickly and correctly... but I
also want something a little more, most of the time.

# Building A Multiplatform Project

One of the things I was keen to do was to explore how easy it was to set up a Kotlin and Compose Multiplatform Project.
Surprisingly easy after I got my head around the ecosystem. I won't dive too far into the details of how a KMP / CMP
project should be structured and what libraries you should use but suffice to say it's easy to look up. That was one
thing that I didn't fully appreciate when I started and wished that I had used a project wizard or a pre-existing
project to save me time. Nevertheless, it was pretty easy over the course of one evening to fully convert my simple two
module Android project created using Android Lightbuild to a four module multiplatform project using the Kotlin
Toolchain.

My structure tries to follow what I started with Lightbuild in so far as I want slim "frontends" as much as possible
with all the heavy lifting and "common" code in a separate KMP / CMP module.

```
//core

//android -->  //core
//jvm --> //core
```

* `//core` - contains all the multiplatform code as usual, the logic, the theme, the views, etc.
* `//android` - contains Android specific code such as Activities and depends on //core.
* `//jvm` - contains JVM specific code (enough to draw the UI window) and depends on //core

## Adding A New Target, WASM

Once the project set up was created adding another "frontend" such as WASM JS was easy! I literally just added enough to
render in a browser the same shared multiplatform application.

```yaml
product: wasm-js/app

apply:
  - //common.module-template.yaml

dependencies:
  - //core
  - $libs.jetbrains.compose.ui

settings:
  compose:
    enabled: true
    version: 1.13.0
```

```kotlin
fun main() {
    ComposeViewport(document.body!!) {
        PodsAndPodsAndPodsAndPodsTheme {
            PodsAndPodsAndPodsAndPodsApp()
        }
    }
}
```

That's literally _all_ I have in my `//web` module. And, for sure, that will grow the more complicated the application
gets but for rendering a few sample screens with some navigation that was really simple.

## Choosing Libraries

What caught me off guard was that I needed to be careful about choosing libraries. Not all libraries that you're fond of
work in the way you think they will within a multiplatform project. This was my naivety with KMP, but it makes sense to
me now. For example, I was expecting my Lightbuild project dependencies to all be KMP ready and have targets for all the
targets that I need. Most were not and only had JVM / Android targets. The answer in a lot of cases was to use a high
level abstraction in the form of an actual KMP library that handled the different targets.

For example with my testing library `junit:junit:4.13.2`: I had to swap this out for a KMP one that worked without
complaining about the fact that it wasn't targeted for JS `org.jetbrains.kotlin:kotlin-test`. So far I managed to find
_most_ of what I needed this way. However, I still needed to use a few `expect` / `actual` tricks especially around the
Theming side of things.

```kotlin
// In //core.
@Composable
internal expect fun platformDynamicColourScheme(darkTheme: Boolean): ColorScheme?

// In @android.
// Note the Android specific stuff `Build` / `LocalContext`.
@Composable
internal actual fun platformDynamicColourScheme(darkTheme: Boolean): ColorScheme? {
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        val context = LocalContext.current
        if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
    } else {
        null
    }
}

// In @nonandroid.
// Note apparently we don't care about dynamic colours outside of Android.
@Composable
internal actual fun platformDynamicColourScheme(darkTheme: Boolean): ColorScheme? = null
```

## Aliases

Actually you might notice something a little strange in the way I have written that last part. This is something that I
discovered whilst playing around with the Kotlin Toolchain called [Aliases][7]. Applying an alias to your module like
this:

```yaml
aliases:
  - jvmAndAndroid: [ jvm, android ]
  - nonAndroid: [ jvm, wasmJs ]
```

Allows you to do two things within that module. First it allows you to simplify the dependency section and create what I
would have traditionally though of as a source set for your alias. Here I have extracted a dependency that is _only_
required on the JVM and Android - maybe because it only has those targets.

```yaml
dependencies:
  - $compose.hotReload.runtimeApi
  - $libs.jetbrains.androidx.lifecycle.runtime
  - $libs.jetbrains.compose.ui
  - $libs.jetbrains.compose.ui.graphics
  - $libs.jetbrains.compose.ui.tooling.preview
  - $libs.jetbrains.compose.material3
  - $libs.jetbrains.compose.material3.adaptive.navigation.suite
  - $libs.jetbrains.compose.material.icons.extended
  - $libs.jetbrains.navigationevent.compose

dependencies@jvmAndAndroid:
  - $libs.jetbrains.compose.ui.tooling
```

Second aliases allow you to easily separate your code

{{< figure figcaption="Aliases allow you to easily create source set like directories." >}}
{{< img src="aliases.png" >}}
{{< /figure >}}

The directory marked `1` is your normal run-of-the-mill directory where you should put all of your truly multiplatform
code. Directories `2` and `3` are special directories that contain Android and non Android only code that we have the
ability to use via the build tooling. I think that's pretty neat!

[7]: https://kotlin-toolchain.org/latest/reference/module/#aliases

# Did That Deliver On The Promise?

At the start of this post I suggested that one of the reasons JetBrains wanted to create the Kotlin Toolchain was to
improve the user experience of creating a Kotlin project. Did it deliver? Yes I think it did. The project auto syncs (I
know that is easily achieved in Gradle but for the longest time I didn't know how to turn that on within Android
Studio). It's easy to create new modules. The IDE suggestions and quick fixe are mostly all there. The error messages in
the console are actually useful. And maybe most importantly there's a small number of ways you can fuck things up. If
anything, I think that is the biggest selling point over Gradle. I didn't feel like I needed to read several different
versions of "the accepted way" of doing things. I didn't need to do a deep dive into the history of ten prior versions
of Gradle to understand how to use an API. I very seldom felt I needed to read the actual source code to understand what
the heck the build tool was doing. All absolute pluses. I think I first used Gradle at about version 2 or 3 at the
latest so have gone through my Gradle story arc by now. Most of the UX improvements that the Kotlin Toolchain (and
Android Lightbuild) offer are _that_ relevant to me any more. But OMG I wish I had something like this back in the day.

After playing around with using the build system of the Kotlin Toolchain I am looking forward to trying to create an
even more complex application to see where it breaks down. If I am honest I think the future of using Gradle is here to
stay for a long time, but I am very impressed with what I have see so far.