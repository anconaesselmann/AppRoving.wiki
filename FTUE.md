# Getting started

Play with the [demo app](app-rover-demo://open) to learn about controlling apps with AppRoving

# Integrating with your own project

- Add the [{spm_dependency_name}](https://github.com/anconaesselmann/AppRoving) dependency to your Xcode project
- Create one or more Settings schema in your project

```
import AppRoving

struct FeatureFlags: DebugSettings {
    static let name: String = "Feature Flags"

    @XCDebugValue
    var showNewFeature: Bool = false
}
```

- Initialize `{spm_dependency_name}` in your `App` `struct` or your `UIApplicationDelegate` / `NSApplicationDelegate`

```
import AppRoving
@main
struct MyApp: App {

    init() {
        do {
            try XCDebugger.shared
                .register(FeatureFlags.self)
                .start()
        } catch {
            assertionFailure()
        }
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

- Build your project. The console will print a path to import into AppRover. Press `􀆔` + `􀆞` + `G` in the [import 􀈄](app-rover://import) dialogue to paste the directory. Alternatively drag your [devices](app-rover://finder?id=devices) directory into the main AppRover window to import and start monitoring all currently installed `iOS` / `ipadOS` / `tvOS` / `watchOS` simulators.
- Read settings in your project:

```
import AppRoving

struct ContentView: View {

    @StateObject
    var debugging = XCDebugObserver()

    var body: some View {
        VStack {
            if XCDebugger.get(\\FeatureFlags.showNewFeature) {
                Text("New feature")
            } else {
                Text("New feature hidden")
            }
        }
        .padding()
    }
}
```

- `XCDebugObserver()` will refresh your SwiftUI view when a setting is changed with AppRover
