Setup
-

1. Clone the project onto your linux server. 

2. Enter the directory and type `npm install`.

3. Create a new file named `config.json`. Each one of your projects can be entered into this file. 

```
{
        "port": 8000,
        "secret": "secretHash",
        "projects": [
                {
                        "name": "minehut/maps",
                        "directory": "/home/maps"
                },
                {
                        "name": "minehut/rotations",
                        "directory": "/home/rotations"
                }
        ]
}
```

The `port` is what port the http server will run on. Fill out the `secret` field with any password you want.
For each project, the `name` should be the github username followed by the repository name. In the example, I'm cloning the Maps and Rotations repos from [Minehut](https://github.com/minehut).

4. Start the server with `npm start`.

5. Go to the github page of the repository you want to auto deploy. Click Settings -> Webhooks. 

6. Add a new webhook. For the url, enter `http://127.0.0.1:8000/webhook` (replace the ip and port with the ip of your server and the port you designated in the config file). For content type, select `application/json`. Finally, enter the secret key you entered into the config file earlier. You can leave all other settings as default.

7. You're done! The repository should now auto deploy. 