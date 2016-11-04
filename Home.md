# Roadmap

The **ownCloud Zimlet** currently is designed for Zimbra 8.6, at this time it is not being developed or tested for Zimbra 8.7.


The newer **WebDAV Client** is in development and is designed for Zimbra 8.7. A RC version is available for install.

1. _Optionally set a password when sharing via link (ownCloud / Nextcloud only) [this is completed]_
2. _Option NOT to store the DAV path on the server. [this is completed]_
3. _Fix 8.7 regression around selecting various types. (conversations and messages) See Github issue. [this is completed]_
4. Attach mails from DAV, using serverside Java, don't send attachment via the client.
5. _Simplified installer. [this is completed]_


The following features are requested by people, but are as of yet unplanned:

1. _Preview documents, images, etc.[works for pdf,jpg,jpeg,png,txt,mp4,webm], with optional LibreOffice conversion enabled also: docx,doc,xlsx,xls,pptx,ppt,odt,ods,odp. On CentOS 7 only: djvu_
2. _Add the possibility of choise webdav/owncloud folder when you save an attachment or email to WebDAV (on every upload).[this is completed]_
3. Possibility of share folders with other Zimbra accounts.4. 
4. Upload files with drag&drop.
5. Version control on files (like briefcase).
6. _Support of multiple languages using .properties files. We can support spanish and catalan translations.[90% used language strings from core Zimbra, so we don't need properties files.]_
7. _Sorting filelist by clicking a column header.[this is completed]_
