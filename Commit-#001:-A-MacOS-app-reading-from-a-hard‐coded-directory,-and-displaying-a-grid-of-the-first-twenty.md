We choose a desktop (MacOS) version because we can easily develop against large collections of files on disk.

Beyond that, we just want to learn to read from a directory, and display Flutter Image widgets displaying those images.

More when we have that commit polished.

### First problem: MacOS file access "entitlements"
When we first run our code, which tries to read the Pictures folder, we get:
```
Performing hot reload...                                        
flutter: :DPR> :got-dir!!!!!!!!! Directory: '/Users/kennethtilton/Pictures/lightbox'
Reloaded 2 of 708 libraries in 4,178ms (compile: 40 ms, reload: 43 ms, reassemble: 4085 ms).
[ERROR:flutter/runtime/dart_vm_initializer.cc(41)] Unhandled Exception: PathAccessException: Directory listing failed, path = '/Users/kennethtilton/Pictures/lightbox/' (OS Error: Operation not permitted, errno = 1)
```
So we navigate to the project `macos` directory and open `Runner.xcworkspace`, and give read access to the Pictures folder.

insert pictures-entitlement.png
