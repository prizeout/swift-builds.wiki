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
           try super.setCredentials(sessionId: "XXXXXXX", partnerId: "XXXXXXXXX", 
                                       userId: "abc123", balance: 2000, environment:Environment.candidate)
        } catch {
            print("Error Setting Credentials")
        }
        super.viewDidLoad()
    }
}
```

### Events 
There are two events you can override in your subclass implementation of the view controller, one for each of our callbacks. You will need to override the `onClose` method to control navigation out of the widget. Overriding of the `onInit` method is optional. 

#### onClose
Your view controller should provide an override of the `onClose` method where your code will navigate back to the appropriate place in your app. 





## Using the `PrizeoutSafariView` 

We also offer the functionality to launch the widget using iOS's underlying safari functionality. This will launch the widget in a safari style view (without a navigation bar) and provide the user will all the functionality of the widget. The key difference with this implementation is that it shares the cookie space with the users safari instance and any authentication tokens can be leveraged to provider a smoother experience. 

