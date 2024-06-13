## In LEL you can change your website as many times as you want just follow the steps below

- Download all of your HTML files and open FilesRemote. 
- Go to /etc/nodogsplash/htdocs (FOR WEBSITES ON A USB DRIVE GO TO /mnt/sda1) and delete everything inside except for splash.html and status.html.
- Upload all of your HTML files one by one into the htdocs folder in files remote by clicking the upload button. 
- Once uploaded, open splash.html and find the line that says `window.location.href = "Rural Cemetery.html";`. Edit the Rural Cemetery.html to the .HTML file name of the homepage you uploaded that you want to be first displayed when connected to the router. for example: I could change it to `window.location.href = "home.html";`

Please note that if you configured this during installation the Rural Cemetery.html could be something different.

#