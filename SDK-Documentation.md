This document outlines simple SDK usage and method documentation for Plattar SDK v1.14.x onwards.

#### Simple Integration

###### The base Plattar Engine can be setup with only a few lines of code. Examine the Demo app provided with this sample repository on a full working version.
```swift
import PlattarSDK

// check if Augmented Reality is supported.
if (PlattarCVSession.isARSupported()) {
     // initialise the base instance of the Engine. The PlattarEngine interface
     // is thread safe and can be called from different threads.
     let app:PlattarEngine = PlattarCVSession.initPlattarView() as! PlattarEngine
     
     // grab our app code from info.plist file. The app code is a String which can
     // be generated via the Plattar API. See the "How to Generate App Key" Guide for more info
     let appCode:String = Bundle.main.object(forInfoDictionaryKey: "APP_CODE") as! String

     // Before we do anything, we must setup our engine. This is a fairly expensive process
     // which internally initialises the base UI/Template/AR Systems. Avoid using this function
     // multiple times if battery consumption is an issue. The setup() function can be run
     // pre-emptively to pre-setup all required systems, allowing for a faster startup.
     app.setup(PlattarSettings(keyString: appCode))

     // This will start the Plattar Engine in an asynchronous manner. It will take a few seconds depending
     // on device speed and internet connection. Due to the nature of Augmented Reality, this function will
     // utilize and use up the battery quickly. If Augmented Reality is not required, the engine should be
     // paused to save battery power.
     app.start()

     // once AR starts, it is the devs responsibility to put everything for display. The Plattar Engine
     // provides a single UIView which should be grabbed and put on display manually. For optimal results
     // the App View should be the same size as the Device Screen. Use the resize() functionality if
     // different sizes are required.
     let appView:UIView = app.getParentView()
}
```

#### PlattarEngine Documentation

###### The setup function must be called before any other function. This will initialise the primary internal interfaces and pre-allocate some internal memory for usage by the Engine. It will also kick off some threaded jobs to pre-download and setup data which will be used by the app. This function should only be called once. 
```swift
app.setup(settings)
```

###### Due to the Asynchronous nature of the Plattar Engine, it is useful to listen for various events as they occur within the engine. For a full list of events, see WebEvent enum in PlattarWebEvent.h in the PlattarSDK.framework. 
```swift
app.register(forEventCallback:WebEvent, withCallback:{(dict:[AnyHashable : Any]?)  -> Void
```

###### There are cases where direct access to the various internal views is required. This function will return the managed view which is used for rendering the 2D UI (as defined in the CMS) and the 3D Augmented Reality scene. This view uses WebGL internally to perform all the rendering commands.
```swift
app.getContentView() as! UIView
```

###### There are cases where direct access to the various internal views is required. This function will return the managed view which is used for rendering the Camera/World view. This is required to immerse the user in the 3D Augmented Reality world. This view uses Metal internally and camera data is delivered via ARKit.
```swift
app.getCameraView() as! UIView
```

###### This function will return a parent view which encapsulates the Content/Camera views internally. Use this view and add it into your own view hierarchy.
```swift
app.getParentView() as! UIView
```

###### This function will resize the UIView instance returned by app.getParentView(). Use this to modify the View size into something custom. It is recommended for optimum performance, the view should be the size of the device screen.
```swift
app.resize(newSize)
```

###### This function will resize the UIView instance returned by app.getParentView(). Use this to reset the size of the View into the current screen size. This is also the default.
```swift
app.resizeToScreenSize()
```

###### Starts the Augmented Reality engine and loads the 2D UI as defined via the Plattar CMS. This can be a lengthy process dependant on device speed and internet connection speed. Once the Engine has started, Battery consumption will be higher until stopped or paused. 
```swift
app.start()
```

###### Pauses the Augmented Reality module however the 2D UI will still be functional. User actions such as these locks down the system. This means that the template engine will not be able to resume the engine by itself. The template engine is also capable of pausing/resuming the AR module if AR is not being used.
```swift
app.pause()
```

###### Resumes the previously paused Augmented Reality module. The Augmented Reality engine can now be paused via the template engine automatically if it's not being used (ie, for cases that the user is only navigating the 2D UI and background camera is not visible)
```swift
app.resume()
```

###### Hides the current views. This will internally pause the Augmented Reality engine and pop the 2D UI/Camera Views from the parent view hierarchy. Use this if Augmented Reality is no longer being used and battery needs to be saved. Some background processes will still run.
```swift
app.hide()
```

###### Places all the previously hidden views back into display.
```swift
app.show()
```

###### Destroys the current Engine, deallocates all memory and resets the instance. All background processes will be ended. Use this function if Augmented Reality should no longer be used for the current instance of the app. To re-initialise the engine into a new state, run the setup() function again.
```swift
app.destroy()
```