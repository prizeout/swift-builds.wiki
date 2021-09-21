Now that everything has been sorted out with all your accounts you are ready to integrate your code. There are various ways to integrate our widget into your application and you should chose the integration based on your desired experience, various aspects of the options will be discussed here so you can make the best decision possible. Please consider the pros and cons of each implementation before making a choice, if you have any questions please feel free to open a ticket and ask!

## Environments 

Prizeout will provide you with two sets of credentials, your initial testing credentials will be for the `sandbox` environment and once all your integration and testing work is completed you will be provided `production` credentials. Environments for all Prizeout native resources can be set with the `Environment` enum; 

```swift

Environment.sandbox
Environment.production

```


## Subclassing `PrizeoutViewController`

We provide a view controller that contains everything it needs to load the widget into an empty view as long as you provide your credentials. The simplest implementation for sub-classing the `PrizeoutViewController` would look as follows 

```swift

import Prizeout

class ViewController: PrizeoutViewController {
    
    override func viewDidLoad() {
        do{
           try super.setCredentials(sessionId: "XXXXXXX", 
                                    partnerId: "XXXXXXXXX", 
                                    userId: "123", 
                                    email: "test@prizeout.com
                                    balance: 2000, 
                                    environment:Environment.sandbox)
        } catch {
            print("Error Setting Credentials")
        }
        super.viewDidLoad()
    }
}
```

#### Display options 
When subclassing the view controller you should consider the various options for setting presentation style if you are presenting this modally to a user. As of iOS 13 Apple has a [new default card style presentation for modals when left in the `automatic` mode](https://developer.apple.com/documentation/uikit/uimodalpresentationstyle/automatic). This has the advantage of displaying our widget and allowing a top-down swipe exit leveraging the native functionality within iOS along with your override of the Prizeout [`onClose`](https://github.com/prizeout/swift-builds/wiki/How-To-Integrate#func-onclose) function. [You can also chose `fullscreen`](https://developer.apple.com/documentation/uikit/uimodalpresentationstyle/fullscreen) which will present the modal on the whole screen. You can leverage the [`onClose`](https://github.com/prizeout/swift-builds/wiki/How-To-Integrate#func-onclose) override to then do any exit navigation you need to do. 



### Events 
There are two events you can override in your subclass implementation of the view controller, one for each of our callbacks. You will need to override the `onClose` method to control navigation out of the widget. Overriding of the `onInit` method is optional. 

#### `func onClose`
Your view controller should provide an override of the `onClose` method where your code will navigate back to the appropriate place in your app. For example, if you are using a navigation controller and have pushed the `PrizeoutViewController` onto the view stack you can dismiss it as follows:

```swift
    override func onClose(){
        self.dismiss(animated: true, completion: nil)
    }
```

#### `func onInit` 

This is the native override for our web `onInit` callback, you can use this to deal with anything you might want to deal with in the background after the widget has initialized. There is no requirement to override this, it's provided for you if you need it. 

