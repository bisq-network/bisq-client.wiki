# Summary
As detailed in the [Technical Analysis](https://github.com/bisq-network/bisq-client/wiki/Technical-Analysis), we will be using Kotlin Multi Platform (KMP) to develop a cross-platform application that is able to take advantage of shared code and a purely native user experience for each platform. This means a majority of shared code is written in Kotlin with a small presentation layer written in native code (i.e. Swift for iOS, Kotlin for Android).

# General Guidelines
- Follow [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) and [style guide](https://developer.android.com/kotlin/style-guide).
- Follow [Swift design guidelines](https://swift.org/documentation/api-design-guidelines/) and a consistent style such as [Google's](https://google.github.io/swift/) or [raywenderlich](https://github.com/raywenderlich/swift-style-guide).

# Declarative UI Design
The newest paradigm for native desktop and mobile development is a declarative UI design which essentially means describing how the UI should look like for the different states, without managing the state directly. This paradigm has been in use in the Javascript ecosystem for some time now, and is just becoming popular with native desktop and mobile development.

# Example Implementations

## D-KMP
[This article](https://danielebaroncelli.medium.com/the-future-of-apps-declarative-uis-with-kotlin-multiplatform-d-kmp-part-1-3-c0e1530a5343) describes a declarative UI design with KMP using the MVI (Model-View-Intent) pattern. [This repo](https://github.com/dbaroncelli/D-KMP-sample/) is the corresponding implementation and provides an example of supporting mobile, desktop, and web platforms. This design also attempts to share the view model, but uses a "hacky" approach since there is no native solution with KMP and has several shortcomings that make it not the ideal approach.

<img src="https://user-images.githubusercontent.com/603793/136459237-8370bbe5-e499-47c9-aec9-7dfe0cc8b6b2.png" height="500">

_**Figure 1:** Various components of a declarative UI design with KMP using the MVI pattern ([source](https://danielebaroncelli.medium.com/the-future-of-apps-declarative-uis-with-kotlin-multiplatform-d-kmp-part-1-3-c0e1530a5343))._

## Food2Fork-KMM
One of the best example implementation that I have seen thus far is the [Food2Fork-KMM](https://github.com/mitchtabian/Food2Fork-KMM) project that utilizes a clean architecture design and shares as much common code as possible, though has the view model within the platform specific layer - this provides a natively supported implementation.

<img src="https://raw.githubusercontent.com/mitchtabian/Food2Fork-KMM/master/assets/clean_architecture_kmm.png" height="500">

_**Figure 2:** Clean architecture design ([source](https://github.com/mitchtabian/Food2Fork-KMM))._

## ACINQ Phoenix Bitcoin Wallet
When building the [Phoenix wallet](https://github.com/ACINQ/phoenix) for iOS, ACINQ researched various options and decided to utilize KMM. They have a medium post [here](https://medium.com/@ACINQ/when-ios-cdf798d5f8ef) detailing their decisions.

## Other Examples
- https://github.com/JetBrains/compose-jb/tree/master/examples/todoapp is a good example implementation supporting mobile, desktop, and web platforms.
- https://github.com/joreilly/PeopleInSpace is another good example implementation supporting mobile, desktop, and web platforms.