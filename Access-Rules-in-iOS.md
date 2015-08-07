The following article illustrates how to troubleshoot the whitelist for an iOS app generated with ManifoldJS using [Xcode](https://developer.apple.com/xcode/).

For information on how to do the same in other platforms, see:
- [Access Rules in Android](Access-Rules-in-Android)  
- [Access Rules in Windows](Access-Rules-in-Windows)

In this walkthrough, you will create a new application to host the [Shiftr](http://shiftr.azurewebsites.net) site and then configure its whitelist.

1. Generate a new iOS hosted web application by running [ManifoldJS](https://www.npmjs.com/package/manifoldjs) against Shiftr's home page.

  ```
  manifoldjs http://shiftr.azurewebsites.net -p ios
  ```

1. Open the generated iOS project in Xcode, build the iOS app and run it on a device or the simulator.

  ![Running the Shiftr App in iOS](images/shiftr-ios.png)

1. In Xcode's output window, examine the diagnostic messages while you use the app to vote for each developer framework as it comes across the screen. Whenever an access rule denies a request, it logs a message to the output window indicating the URL that was blocked. Verify that all network requests succeed and that the output window does not show any rejections.

  ![Examining the Console Log](images/shiftr-console-log-ios.png)

1. When you reach the page showing ASP.net (the order is random), click the **home page** link and notice that, because the URL is not whitelisted, the page is launched in the browser instead of the app, and the output window shows that the URL was rejected.

  ![Network Request Blocked by Access Rule](images/shiftr-whitelist-ios-failure.png)

1. Now, open **manifest.json** in the _[yourapp-folder]/cordova_ folder and insert a new entry for "_https:<span></span>//github.com/aspnet_" into the **mjs_access_whitelist** array, as shown below (the first two entries should already be there).

  ``` JSON
    "mjs_access_whitelist": [
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css"
        },
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/fonts/glyphicons-halflings-regular.woff"
        },
        {
            "url": "https://github.com/aspnet"
        }
    ]
  ```

1. Open a Terminal window and change the current directory to the _[your-app-project]\cordova_ folder. Execute the following command to build the Cordova project again and apply the updated access rules.

  ```
  cordova build
  ```

  > **Note:** When you rebuild (or prepare) the Cordova project, it invokes a plugin hook that processes the W3C manifest and updates the app's configuration with the specified rules.

1. Deploy and run the updated app in the device (or simulator.)

1. Go to ASP.net's home page again and notice that even though it now opens inside the app, it doesn't render correctly.

  ![Rendering Issues Due to Blocked Network Requests](images/shiftr-aspnet-ios-failure.png)

1. Review the messages in the output window indicating that some of the CSS and script files used in the page are being blocked.

  ![Identifying Blocked Network Requests](images/shiftr-aspnet-whitelist-ios-failure.png)

1. Update the **manifest.json** file by adding the last three entries shown below to the whitelist. (Presumably, you should see the same URLs listed among the requests that failed previously.)

  ``` JSON
    "mjs_access_whitelist": [
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css"
        },
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/fonts/glyphicons-halflings-regular.woff"
        },
        {
            "url": "https://github.com/aspnet"
        },
        {
            "url": "https://avatars1.githubusercontent.com/u/6476660"
        },
        {
            "url": "https://assets-cdn.github.com/assets/mobile/index-*.css"
        },
        {
            "url": "https://assets-cdn.github.com/assets/mobile/index-*.js"
        }
    ]
  ```

    One of the blocked URLs in the output includes query string parameters, which are not currently supported in an access rule. Notice that the rule for this URL was created without them.

    In addition, you can see that some of the rules contain wildcards. While it's always recommended to be as specific as possible when creating rules, sometimes the URL for a resource is updated over time or may vary depending on various factors. Using a wildcard in such cases ensures that the app can handle a range of related URLs.

1. Build and deploy the updated app to the device (or simulator), run it, and then test ASP.net's home page again.

  ![Successful Render After Enabling Network Access](images/shiftr-aspnet-ios-success.png)

1. Notice that the page now renders correctly with the diagnostic output showing the previously blocked CSS and script files loading successfully, but now there are more requests failing. These originate from the previously blocked CSS and script files that are in turn generating additional network requests. As you can see, building the whitelist is an iterative process that will be different for every app.

  ![Network Capture Showing Additional Network Requests from Previously Blocked Resources](images/shiftr-aspnet-whitelist-ios-success.png)

#### Using Wildcards in Access Rules
It's always a good idea to be as specific as possible and only allow access to URLs that are needed by the application and are known to be safe. However, it may be the case that the entire set of required URLs cannot be easily determined or that it might be necessary to whitelist a large number of resources under the same path, and specifying each one individually would be impractical. In such cases, you may want to create a single rule that uses wildcards to grant access to a URL path and all its children.

To illustrate this, you'll now modify Shiftr's manifest to take advantage of this capability.

1. Update **manifest.json** again and replace the _github.com/aspnet_ entry with a single entry that uses a wildcard to grant access to any URL under the _github.com_ domain.

  ``` JSON
    "mjs_access_whitelist": [
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css"
        },
        {
            "url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/fonts/glyphicons-halflings-regular.woff"
        },
        {
            "url": "https://github.com/*"
        },
        {
            "url": "https://avatars1.githubusercontent.com/u/6476660"
        },
        {
            "url": "https://assets-cdn.github.com/assets/mobile/index-*.css"
        },
        {
            "url": "https://assets-cdn.github.com/assets/mobile/index-*.js"
        }
    ]
  ```

1. Test the app again and verify that it loads ASP.NET's home page inside the app as well as the pages for Express, GWT, and Knockout, which are also hosted in GitHub.

> **IMPORTANT:** While using wildcards in access rules is convenient, it should be used with caution and only after careful evaluation of the associated scope. Always keep in mind the consequences of allowing access to potentially malicious content.
