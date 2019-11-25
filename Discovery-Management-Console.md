Running signed JNLP with local files
====================================

This tip can be used to help troubleshoot problems with running the Discovery Management Console (Java JNLP) or can potentially be used as a workaround if the console is not working for you. For instance, if you are seeing com.sun.deploy.net.FailedDownloadException while attempting to run the console.

1.  Download the signed jars dist/lib/sign/\*.jar from the TADDM server to your workstation.
2.  Click the Start Discovery Management Console button on the TADDM splash screen and download the confignia.jnlp file to the same directory where you downloaded the sign jars.
3.  Edit confignia.jnlp and change the codebase at the top (line 3) to codebase="file:/C:/cmdb/dist/lib/sign" using your disk location where you have downloaded the jar and jnlp files.
4.  Open the Configure Java dialog (javaws -viewer), click on the Security tab. Click "Edit Site List...". Add location "file:/" to the list. You might see a warning, ignore it.  
      
    ![](../raw/master/editor_image_3500119b-7509-4cdf-83c1-8ed6b78499d9.png)
5.  Still in Configure Java, on the General tab, click View... button. Delete any cached TADDM applications. Close Configure Java.
6.  Double click your edited confignia.jnlp to launch. You might see some warnings and prompts. Click through all of those to launch the console.