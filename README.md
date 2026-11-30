# OpenTag
This is my project of creating and developing an ecosystem free tracking system and an opensource bluetooth tracker. It is developed on a seed studio XIAO-nRF52840 board. I don't know if it works on any other, I didn't have time and money to test it. I would appreciate if you tested it, you send me a feedback of your results.\
Same goes for browsers. Other than the tracker everything else works as intended in every browser. Chromium browsers will 100% work, but I don't know what workaround you need for it in other browsers.

If you want to host it yourself, it is an option too and it's detailed below Hosting

# How to use it:
 1. Download the latest [release](https://github.com/lippi02/OpenTag/releases)
 2. Unpack the downloaded ZIP file
 3. Download and Install Arduino IDE
 4. Install Seeed nRF52 Boards by Seeed Studio
 5. Connect your board to your PC and Upload the code
 6. Open Google Chrome
 7. Go to: chrome://flags/#enable-experimental-web-platform-features and Enable it.\
 8. Create an account
 9. Connect to your bluetooth tracker
 10. Add your devices, that you want to track
 11. You are done!
(Task 1 to 8 needs to be done only at the first time setup)

# Hosting it from TrueNAS
 1. Install NGINX Proxy Manager Plus (Use Host Path, instead of ixVolume)
 2. Create a Custom App for the backend (Discover Apps, 3 dot, Install via YAML) using the truenas-custom-app.yaml
 3. Create a DDNS (I used [No-IP](noip.com), but you can use whatever you want)
 4. Move the opentag folder into the NGINX's host folder eg: "\\TRUENAS\apps\nginxpmplus\opentag" (This is a generic location, you may have to change it according to your setup. Also you need to give yourself permissions to nginx's folder in TrueNAS), or a separate folder, you linked to nginxpmp with a mount path in it's app settings (This is the preferred option)
 5. Create a Proxy Host (values use "" for better visibility. Copy it without them), where: Domain Name: "{Your DDNS}"; Scheme: "path:" ; Forward Hostname / IP / Path: "/data/opentag/webapp/" (You may have to change it according to your setup); Leave everything else as is
 6. Go to Custom Locations /path: "/ws/"; Scheme: "http://"; Forward Hostname / IP / Path: {Your NAS' IP}; Forward Port: "3000"
 7. Scroll down and click on "Add Location", then fill everything as in step 14, but /path: should be /api/ instead of /ws/
 8. Switch to TLS, In the dropdown menu select "Request a new Certificate"; and check "Force HTTPS"; Leave everything else as is\
    (You may have to open a port on your router if NGINX throws an error: (This may differ between manufacturers)
     1. Service name: OpenTag HTTP; Protocol TCP; Internal host: {Your Truenas IP Address}; External port: 80, Internal port: 30361 (This is the default port, that NGINX uses, your may differ according to your setup)
     2. Service name: OpenTag HTTPS; Protocol TCP; Internal host: {Your Truenas IP Address}; External port: 443, Internal port: 30362 (This is the default port, that NGINX uses, your may differ according to your setup))
 9. If you did everything right and click on Save, your DDNS Address should be accessible and now you can see your OWN hosted website\
(You may also have to setup a DDNS service in your router to prevent a non-accessible website, because your ISP changed your public IP. But the process differs between manufacturers)
