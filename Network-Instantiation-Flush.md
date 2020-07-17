After creating or joining a server it is necessary to call NetworkObject.Flush on the related NetWorker.
This is to notify Forge that unity is ready and it is possible to spawn NetworkBehaviors into the scene.

The function gets automatically called by the NetworkManager when you switch scenes if "Automatic Scenes" is ticked on said NetworkManager. (This is also what happens during the default MultiplayerMenu).

_**Note:** `Flush` needs to be called on both the server and the client_

On the server:
```cssharp
        int maxAllowedClients = 32;
        UDPServer server = new UDPServer(maxAllowedClients);
        server.Connect(port:8888);
        NetworkManager.Instance.Initialize(server);
        NetworkObject.Flush(server);
```

On the client when not switching scenes or switching scenes manually:
```cssharp
    client.serverAccepted += OnAccepted;

    ...

    public void OnAccepted(NetWorker sender)
    {
        NetworkObject.Flush(sender);
    }
```

If you are manually loading new scenes then `Flush` needs to be called every time when the new scene loaded on **both the server and the client**. The easiest is to subscribe to Unity's `SceneManager.sceneLoaded` event. Optionally you could use the `NetworkManager.SceneReady` method just like it would be used when "Automatic Scenes" is turned on.