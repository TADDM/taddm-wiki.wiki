TADDM allows for collection of config files during computer system discovery. This is configured under "Computer Systems" in the Discovery Management Console.

![](../raw/master/editor_image_9cf9c60b-4428-4a03-8ac5-56b86e065f13.png)

Configuration files are collected on a computer system type basis. Open the template that matches the type you wish to target for collection. Ensure that the template is enabled.

![](../raw/master/editor_image_4095ff8b-503d-4354-8937-90a3b942a5f0.png)

Click on the Config Files tab to input the configuration files to capture. Click Add to define the file capture.

![](../raw/master/editor_image_5c8bded4-d1f8-45eb-88ac-b14f6b63e503.png)

Now we want to configure TADDM to recursively collect configuration files according to a name with wildcard. For example, we want TADDM to collect all \*.config files under /app or any sub-directory under /app.

### TADDM versions prior to 7.3.0.3

[APAR IV79730](http://www-01.ibm.com/support/docview.wss?crawler=1&uid=swg1IV79730) was created to fix the recursive collection issue with versions of TADDM prior to 7.3.0.3. It is recommended to request and e-fix from IBM support with this APAR so that the default collection method can be used. If this APAR cannot be applied you can workaround the issue by chaining together multiple definitions. The downside is that you will only be able to go so deep. In the example below, we are defining searches down to 3 directory levels deep.

![](../raw/master/editor_image_b97ed4f2-89b8-4314-8a1d-7733cfe66047.png)

### TADDM version 7.3.0.3 or APAR IV79730 applied

With the APAR applied it is much simpler to configure for recursive file capture.

![](../raw/master/editor_image_17a3acd4-c3a4-4e5b-8d5a-d35df48523f2.png)

After discovery, the config files are captured at all levels.

![](../raw/master/editor_image_882cfd28-1563-444f-8c81-633fc77e9e44.png)