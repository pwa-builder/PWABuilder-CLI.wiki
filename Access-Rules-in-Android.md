The following article illustrates how to use the [Android Debug Bridge (ADB)](https://developer.android.com/tools/help/adb.html) to troubleshoot the whitelist for an Android app generated with ManifoldJS.

For information on how to do the same in other platforms, see:
- [Access Rules in iOS](Access-Rules-in-iOS)
- [Access Rules in Windows](Access-Rules-in-Windows)  

In this walkthrough, you will create a new application to host the [Shiftr](http://shiftr.azurewebsites.net) site and then configure its whitelist.

1. Generate a new Android hosted web application by running [ManifoldJS](https://www.npmjs.com/package/manifoldjs) against Shiftr's home page.

  ```
  manifoldjs http://shiftr.azurewebsites.net -p android
  ```

1. Build the Android app and deploy it to a device or an emulator.

  ![Running the Shiftr App in Android](images/shiftr-android.png)  

1. Open a command prompt or terminal window and type the following command to clear existing entries in the Android log.

    ```
    adb logcat -c
    ```

1. Now, run logcat again to view diagnostic information from your application.

  ```
  adb logcat HostedWebApp:V *:S
  ```

  > **Note:** Running the [logcat](http://developer.android.com/tools/help/logcat.html) command from an ADB shell allows you to view debug output from applications currently running. In this case, the output is filtered to only show messages from the [HostedWebApp](https://www.npmjs.com/package/cordova-plugin-hostedwebapp) Cordova plugin.

1. Examine the log output while using the app to vote for each developer framework as it comes across the screen. Whenever an access rule denies a request, you should see the corresponding failure in the log trace indicating which URL was blocked. Verify that all network requests succeed and that the diagnostic output does not show any rejections.

  ![Examining the Console Log](images/shiftr-console-log-android.png)

1. When you reach the page showing ASP.net (the order is random), click the **home page** link and notice that, because the URL is not whitelisted, the page is launched in the browser instead of the app, and the log output shows that the URL was rejected.

  ![Network Request Blocked by Access Rule](images/shiftr-whitelist-android-failure.png)

 > **Note:** Do not close the ADB window as you will need it to view the diagnostic output from the app later on.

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

1. Open a command prompt or terminal window and change the current directory to the _[your-app-project]\cordova_ folder. Execute the following command to build the Cordova project again and apply the updated access rules.

  ```
  cordova build
  ```

  > **Note:** When you rebuild (or prepare) the Cordova project, it invokes a plugin hook that processes the W3C manifest and updates the app's configuration with the specified rules.

1. Deploy the updated package to the device (or emulator) and run the app.

1. Go to ASP.net's home page again and notice that even though it now opens inside the app, it doesn't render correctly.

  ![Rendering Issues Due to Blocked Network Requests](images/shiftr-aspnet-android-failure.png)

1. If you examine the diagnostic output, you will see that some of the CSS and script files used in the page are being blocked.

  ![Identifying Blocked Network Requests](images/shiftr-aspnet-whitelist-android-failure.png)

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

  Finally, the output trace shows a request for the site's favicon that was blocked. While you could create a rule to allow this request to succeed and it would do no harm, it's not necessary since the app does not take advantage of this image.

1. Build and deploy the updated package to the device (or emulator) and run the app, then test ASP.net's home page again.

  ![Successful Render After Enabling Network Access](images/shiftr-aspnet-android-success.png)

1. Notice that the page now renders correctly with the diagnostic output showing the previously blocked CSS and script files loading successfully, but now there are more requests failing. These originate from the previously blocked CSS and script files that are in turn generating additional network requests. As you can see, building the whitelist is an iterative process that will be different for every app.

  ![Network Capture Showing Additional Network Requests from Previously Blocked Resources](images/shiftr-aspnet-whitelist-android-success.png)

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
