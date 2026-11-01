You can reach the Homebridge UI over HTTPS (SSL) by using the DSM Reverse Proxy feature.

1. Open the DSM **Control Panel**
2. Select **Login Portal**
3. Select the **Advanced** tab
4. Select **Reverse Proxy**
5. Click **Create**

Fill in the **General** tab as follows:

- **Reverse Proxy Name:** `Homebridge UI`
- **Source**
  - **Protocol:** `HTTPS`
  - **Hostname:** `*`
  - **Port:** `8443` (set this to whatever port you want to use to reach the Homebridge UI over HTTPS)
- **Destination**
  - **Protocol:** `HTTP`
  - **Hostname:** `localhost`
  - **Port:** `8581` (or the port you set for the Homebridge UI, if you changed it)

Then add WebSocket support. The Homebridge UI uses WebSockets for things like the live logs and the terminal.

1. Select the **Custom Header** tab
2. Click **Create** and choose **WebSocket**
3. Click **Save**

You can now browse to `https://<hostname of nas>:<source port>`, for example `https://192.168.1.20:8443`.

## Use Your Own Certificate (Optional)

By default DSM uses its own certificate, so your browser may show a warning. If you have your own certificate (for example from Let's Encrypt), you can use it for the Homebridge UI:

1. Go to **Control Panel** > **Security** > **Certificate**
2. Click **Settings** and go to the **Configure** tab
3. Find the Homebridge UI reverse proxy in the list and pick your certificate
4. Click **OK**
