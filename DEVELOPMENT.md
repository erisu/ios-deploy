# Development

The 1.x branch has been archived (renamed for now), all development is to be on the master branch for simplicity, since the planned 2.x development (break out commands into their own files) has been abandoned for now.

## Requirements

These are additional requirements to the [README](README.md#requirements), that is needed for development and testing.

* Python
* You need to have a valid iOS Development certificate installed
* Xcode (**NOT** just Command Line Tools!)

## Roadmap

See our [milestones](https://github.com/ios-control/ios-deploy/milestones).

## Testing

To run tests:

```zsh
npm test
```

Under the covers, the above script will:

* Compile the python scripts
* Build and run the Xcode iOS Deploy Tests

## Demo

The included demo.app represents the minimum required to get code running on iOS.

* `make demo.app` will generate the demo.app executable. If it doesn't compile, modify `IOS_SDK_VERSION` in the Makefile.
* `make debug` will install demo.app and launch a LLDB session.
