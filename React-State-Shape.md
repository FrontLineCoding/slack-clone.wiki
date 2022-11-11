# Home Page: No User Logged In
```shell
state: {
    session:{},
    workspaces:{
        all: {},
        owned: {},
        joined: {}
    },
    channels:{},
    messages:{},
    comments:{}
}
```

# Main Page: Logged In User
```shell
state: {
    session:{
        user:{
            id:int,
            username:string,
            email:string,
            firstName:stirng,
            lastName:string,
            image:string
        }
    },
    workspaces:{
        all: {},
        owned: {[{
            workspaceId:int,
            workspaceName:string,
            workspaceImage:string,
            workspaceMembers:{[{user}]}
            }]},
        joined: {workspaceId:int}
    },
    channels:{},
    messages:{},
    comments:{}
}
```

# On Clicking a Workspace
```shell
state: {
    session:{
        user:{
            id:int,
            username:string,
            email:string,
            firstName:stirng,
            lastName:string,
            image:string
        }
    },
    workspaces:{
        all: {},
        owned: {[{
            workspaceId:int,
            workspaceName:string,
            workspaceImage:string,
            workspaceMembers:{[{user}]}
            }]},
        joined: {workspaceId:int}
    },
    channels:{
        channelId:int,
        channelName:string
    },
    messages:{},
    comments:{}
}
```

# On Clicking a Channel
```shell
state: {
    session:{
        user:{
            id:int,
            username:string,
            email:string,
            firstName:stirng,
            lastName:string,
            image:string
        }
    },
    workspaces:{
        all: {},
        owned: {[{
            workspaceId:int,
            workspaceName:string,
            workspaceImage:string,
            workspaceMembers:{[{user}]}
            }]},
        joined: {workspaceId:int}
    },
    channels:{
        channelId:int,
        channelName:string
    },
    messages:{[{
        messageId:int,
        messageContent:string
    }]},
    comments:{}
}
```

# On Clicking a Message
```shell
state: {
    session:{
        user:{
            id:int,
            username:string,
            email:string,
            firstName:stirng,
            lastName:string,
            image:string
        }
    },
    workspaces:{
        all: {},
        owned: {[{
            workspaceId:int,
            workspaceName:string,
            workspaceImage:string,
            workspaceMembers:{[{user}]}
            }]},
        joined: {workspaceId:int}
    },
    channels:{
        channelId:int,
        channelName:string
    },
    messages:{[{
        messageId:int,
        messageContent:string
    }]},
    comments:{[{
        commentId:int,
        commentContent:string
    }]}
}
```