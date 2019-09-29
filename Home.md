Welcome to the YandexSDK wiki!

`Download:`
[https://github.com/jamesheck2019/YandexSDK/releases](https://github.com/jamesheck2019/YandexSDK/releases)<br>
`NuGet:`
[![NuGet](https://img.shields.io/nuget/v/DeQmaTech.YandexDiskSDK.svg?style=flat-square&logo=nuget)](https://www.nuget.org/packages/DeQmaTech.YandexDiskSDK/)<br>
`Help:`
[https://github.com/jamesheck2019/YandexSDK/wiki](https://github.com/jamesheck2019/YandexSDK/wiki)<br>


**Features**
* Assemblies for .NET 4.5.2 and .NET Standard 2.0
* Just one external reference (Newtonsoft.Json)
* Easy installation using NuGet
* Upload/Download tracking support
* Proxy Support
* Upload/Download cancellation support

# List of functions:
* ListAllFiles
* DeleteFile
* DownloadFile
* DownloadFileAsStream
* Upload
* UploadRemoteFile
* CheckIfFileFolderExists
* PreviewFile
* DeleteFolder
* DownloadFolderAsZip
* CreateNewFolder
* ListAllFilesAndFolders
* TrashFileFolder
* MoveAndRenameFileFolder
* CopyAndRenameFileFolder
* PublishFileFolder
* UnPublishFileFolder
* GetFileFolderMetadata
* RenameFileFolder
* ListAllSharedLinksOfUser
* UserInfo
* AddMetaForFile
* ListLatestUploadedFiles
* GetDownloadUrl
* EmptyTrash
* RestoringFileorFolderFromTrash
* CopyingMovingDeletingUrluploadingOperationStatus
* ListPublicLink
* GetDownloadUrlOfFileInPublicFolder
* DownloadFileFromPublicFolder



# Code simple:
```vb.net
Dim Client As YandexSDK.IClient = New YandexSDK.YClient("xxxxxxxxxxxx", YClient.DestinationType.disk)
Dim GTokn= YandexSDK.GetToken.Get_Token(GetToken.ResponseType.code, "xxxxxxxx")
Dim rslt = Await Client.UserInfo()
Dim rslt = Await Client.ListAllFilesAndFolders("/", YdXutilities.Fields._embedded, Nothing, Nothing, True, Nothing, YdXutilities.Sort.name)
```