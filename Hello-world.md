# Hello world
This application demonstrite simple client-server architecture.

# Common Code for Server And Client

**Messages:**

    using ShipCraft.Common.NetworkCore.Messages;
    
    namespace ShipCraft.GameServer.NetworkProtocol.Messages
    {
        public class BasePlayerMessage : BaseMessage
        {
            public BasePlayerMessage(ushort actionId) : base(actionId)
            {
            }
    
            [NetMember]
            public int PlayerId { get; set; }
       }
    
        public class PlayerChatMessage : BasePlayerMessage
        {
            public PlayerChatMessage() 
                : base(MessageActionsConfiguration.PlayerChatActionId)
            {
            }
    
            [NetMember]
            public string Message { get; set; }
        }
    }

**Message registrator:**

    using ShipCraft.Common.NetworkCore;
    using ShipCraft.Common.NetworkCore.Interfaces;
    
    namespace ShipCraft.GameServer.NetworkProtocol.Messages
    {
        public static class MessageActionsConfiguration
        {
            public const int PlayerConnectedActionId = CoreMessageActionIds.CustomActionId + 0;
            public const int PlayerDisconnectedActionId = CoreMessageActionIds.CustomActionId + 1;
            public const int PlayerChatActionId = CoreMessageActionIds.CustomActionId + 2;
    
            public static void RegisterMessageTypes(IActionMessageTypeRegistrator registrator)
            {
                registrator.RegisterActionMessageType<PlayerConnectedMessage>(PlayerConnectedActionId);
                registrator.RegisterActionMessageType<PlayerDisconnectedMessage>(PlayerDisconnectedActionId);
    
                registrator.RegisterActionMessageType<PlayerChatMessage>(PlayerChatActionId);
            }
        }
    }

# Server Side Code

    using System;
    using Lidgren.Network;
    using ShipCraft.Common.NetworkCore;
    using ShipCraft.Common.NetworkCore.Infrastructure;
    using ShipCraft.Common.NetworkCore.Interfaces;
    using ShipCraft.Common.NetworkCore.Messages;
    using ShipCraft.Common.NetworkCore.Server;
    using ShipCraft.GameServer.NetworkProtocol.Messages;
    
    namespace TestServer
    {
        // Controller for handling client messages
        public class ServerChatController : BaseMessageController
        {
            // Handle chat client message
            [MessageActionHandler(MessageActionsConfiguration.PlayerChatActionId)]
            public void ChatMessage(PlayerChatMessage message)
            {
                if (message != null)
                {
                    Console.WriteLine("Chat[{0}]: {1}", message.PlayerId, message.Message);
                }
            }
        }
    
        // Simple server network application
        // See "BaseServerApplication Reference" for more details...
        public class TestServerApplication : BaseServerApplication
        {
            public TestServerApplication(NetServer peer) : base(peer)
            {
            }
    
            protected override void Initialize()
            {
                Console.WriteLine("Initialize");
                base.Initialize();
    
                RegisterMessageController(new ServerChatController());
            }
    
            protected override void RegisterActions(IActionMessageTypeRegistrator registrator)
            {
                base.RegisterActions(registrator);
                MessageActionsConfiguration.RegisterMessageTypes(registrator);
            }
    
            protected override void OnCoreMessage(CoreMessageType messageType, string message)
            {
                base.OnCoreMessage(messageType, message);
                Console.WriteLine("CoreMsg[{0}]: {1}", messageType, message);
            }
    
            protected override bool OnApproveConnection(BaseMessage message, out ApproveResponse response)
            {
                Console.WriteLine("Approve connection!");
                return base.OnApproveConnection(message, out response);
            }
    
            protected override void OnConnectionStatusChanged(NetConnection connection, NetConnectionStatus     status, string description)
            {
                base.OnConnectionStatusChanged(connection, status, description);
                Console.WriteLine("Connection status: " + status + " - " + description);
            }
    
            protected override void OnDataMessage(BaseMessage message)
            {
                Console.WriteLine("New data message");
                base.OnDataMessage(message);
            }
    
            protected override void OnUnhandledMessage(NetIncomingMessage msg)
            {
                base.OnUnhandledMessage(msg);
                Console.WriteLine("Unhandled message!");
            }
    
            protected override void OnException(Exception e)
            {
                base.OnException(e);
                Console.WriteLine(e);
            }
        }
    
        class Program
        {
            static void Main(string[] args)
            {
                // Configuration server listener
                var config = new NetPeerConfiguration("ShipCraftTestApplication")
                {
                    Port = 14242
                };
                config.EnableMessageType(NetIncomingMessageType.ConnectionApproval);
                // Create network server listener
                var server = new NetServer(config);
    
                // Create and start instance of the server network application
                var serverApplication = new TestServerApplication(server);
                serverApplication.Start();
                serverApplication.WaitThread();
                
                Console.WriteLine("...");
                Console.ReadKey();
            }
        }
    }

# Client Side Code

    using System;
    using System.Net;
    using Lidgren.Network;
    using ShipCraft.Common.NetworkCore;
    using ShipCraft.Common.NetworkCore.Client;
    using ShipCraft.Common.NetworkCore.Interfaces;
    using ShipCraft.Common.NetworkCore.Messages;
    using ShipCraft.GameServer.NetworkProtocol.Messages;
    
    namespace TestClient
    {
        // Simple client network application
        // See "BaseNetworkApplication Reference" for more information...
        public class TestClientApplication : BaseClientApplication
        {
            public TestClientApplication(NetPeer peer, IPEndPoint ipEndPoint) : base(peer, ipEndPoint)
            {
            }
    
            protected override void Initialize()
            {
                base.Initialize();
                Console.WriteLine("Initialize");
            }
    
            protected override void RegisterActions(IActionMessageTypeRegistrator registrator)
            {
                base.RegisterActions(registrator);
                MessageActionsConfiguration.RegisterMessageTypes(registrator);
            }
    
            protected override void OnCoreMessage(CoreMessageType messageType, string message)
            {
                base.OnCoreMessage(messageType, message);
                Console.WriteLine("CoreMsg[{0}]: {1}", messageType, message);
            }
    
            protected override void OnConnectionStatusChanged(NetConnection connection, NetConnectionStatus     status, string description)
            {
                base.OnConnectionStatusChanged(connection, status, description);
    
                Console.WriteLine("Connection status: " + status + " - " + description);
            }
    
            protected override void OnDataMessage(BaseMessage message)
            {
                base.OnDataMessage(message);
    
                Console.WriteLine("New data message");
            }
    
            protected override void OnUnhandledMessage(NetIncomingMessage msg)
            {
                base.OnUnhandledMessage(msg);
    
                Console.WriteLine("Unhandled message!");
            }
    
            protected override void OnException(Exception e)
            {
                base.OnException(e);
    
                Console.WriteLine(e);
            }
        }
    
        class Program
        {
            static void Main(string[] args)
            {
                try
                {
                    // Configurate client connection
                    var config = new NetPeerConfiguration("ShipCraftTestApplication");
                    var client = new NetClient(config);
                   
                    // Create instance of the client application and open connection in new thread.
                    var clientApplication = new TestClientApplication(client, new     IPEndPoint(IPAddress.Parse("127.0.0.1"), 14242));
                    clientApplication.Start();
    
                    // Simple client logic without controller
                    Console.WriteLine("Enter command: ");
                    while (true)
                    {
                        var line = Console.ReadLine();
                        if (line == "exit")
                        {
                            clientApplication.Stop();
                            break;
                        }
    
                        // Create new network message and send this to the server
                        clientApplication.SendMessage(new PlayerChatMessage
                        {
                            PlayerId = 1,
                            Message = line
                        });
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine(ex);
                    Console.ReadKey();
                }
            }
        }
    }
