* ### How can I localize the project?

    For localize data you should create custom DataSource class. If you want localize only text - extend DataSource class and override function for texts: they place separately. Read more about сustomization data [here](https://github.com/IvanVorobei/RequestPermission/wiki/Customization)


* ### Error:  "`...whose view is not in the window hierarchy`"?

   It happen because you presented controller when parent controller not show yet. Place call present func in `ViewDidAppear`


* ### I need permission. You can do?

    Of course. Create issue and in few days I added it

* ### What is Sparrow?

    It my small open-source library. I use it for coding faster. Don't worry, it very easy and consist only from swift files