Embed with CocoaPods and the Flutter SDK
===

This method requires every developer working on your project to have a locally installed version of the Flutter SDK. Simply build your application in Xcode to automatically run the script to embed your Dart and plugin code. This allows rapid iteration with the most up-to-date version of your Flutter module without running additional commands outside of Xcode.

The following example assumes that your existing application and the Flutter module are in sibling directories. If you have a different directory structure, you may need to adjust the relative paths.

```
content_copy
some/path/
├── my_flutter/
│   └── .ios/
│       └── Flutter/
│         └── podhelper.rb
└── MyApp/
    └── Podfile
```

If your existing application (MyApp) doesn’t already have a Podfile, follow the CocoaPods getting started guide to add a Podfile to your project.

1. Add the following lines to your Podfile:

```ruby
flutter_application_path = '../my_flutter'
load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')
```

2. For each Podfile target that needs to embed Flutter, call install_all_flutter_pods(flutter_application_path).

```ruby
target 'MyApp' do
  install_all_flutter_pods(flutter_application_path)
end
```

3. Run `pod install`.

> **Note:** When you change the Flutter plugin dependencies in my_flutter/pubspec.yaml, run flutter pub get in your Flutter module directory to refresh the list of plugins read by the podhelper.rb script. Then, run pod install again from your application atsome/path/MyApp.

The `podhelper.rb` script embeds your plugins, `Flutter.framework`, and `App.framework` into your project.

Your app’s Debug and Release build configurations embed the Debug or Release build modes of Flutter, respectively. Add a Profile build configuration to your app to test in profile mode.

> **Tip:** `Flutter.framework` is the bundle for the Flutter engine, and App.framework is the compiled Dart code for this project.

Open `MyApp.xcworkspace` in Xcode. You can now build the project using `⌘B`.


Full documentation on: [Integrate a Flutter module into your iOS project](https://flutter.dev/docs/development/add-to-app/ios/project-setup)