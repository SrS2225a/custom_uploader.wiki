**Uploaders** are the core of how Custom Uploader works. Each uploader represents a configured destination for your files — whether it's a remote API, an FTP server, or a local network share.

This page walks you through:
* What an uploader is
* How to create one
* How to import/export an uploader
* How to select an active uploader

<img src="https://github.com/user-attachments/assets/eb22e0f7-6ae4-463d-bdc9-dc0471b9203f" alt="Main Screen" width="300" />

# What Is an Uploader?
An **uploader** defines the configuration for sending your files somewhere. It contains:
* Destination URL or server info (e.g., API URL, FTP address)
* Headers, tokens, or authentication details
* Request method (e.g., POST, GET, PUT)
* Output parsing rules (for formatting link returns)

>[!NOTE]
>You can create multiple uploaders and switch between them easily depending on your workflow.

# Creating an uploader
Currently, **Custom Uploader** supports two types of uploaders:
|Type|Description|
|----|-----------|
|HTTP|Upload to web services or APIs using a POST/PUT request. Great for image/file hosts.|
|FTP |Upload to remote servers using FTP (standard or FTPS).|


To create an new uploader:
1. Open the app and go to the Uploaders screen.
2. Tap ➕ Add Uploader.
3. Choose either HTTP or FTP.
> [!TIP]
> You can also use some of the template examples (though some of them may require an api key to work, check the hosts site to get one)

# Editing an Uploaer
* From the **Uploaders** page, **swipe the uploader to the left.**
* Make your changes and tap **Save**

# Deleting an Uploader
* From the **Uploaders** screen, **swipe the uploader to the right.**
* Confirm deletion when promoted

# Selecting an Uploder
Once you’ve created one or more uploaders:
* Return to the uploaders page
* Tap the uploader you want to make it active


# Importing & Exporting HTTP Uploaders
You can easily **import** and **export** HTTP uploaders to share configurations or back them up.
>[!NOTE]
>This feature is only available for HTTP uploaders. FTP uploaders currently do not support import/export.
## Exporting an Uploader
To export:
* Go to the Uploaders screen.
* Select the uploader and make it active for the one you want to export.
* Tap the menu (⋮) on the app bar 
* Select Export to generate a sharable JSON file.

## Importing an Uploader
To import:
* Tap the menu (⋮) on the app bar.
* Select Import to select a valid `.json` file file from your device.
* The uploader will appear in your list, ready to edit or use.
> [!Tip]
> You can also use this to download pre-made uploader configs from trusted sources. This also works for ShareX configs

**👉 Next:** Learn how to [[Setup Uploaders|Setting Up Uploaders]] to configure them for the remote file server