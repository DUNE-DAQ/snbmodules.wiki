# Transfers with SNBmodules

Once you have successfully setup the full environment, it's now time to move files around !


## Special note Rclone http server

## Custom commands
### Bookkeeper

- Collect data from clients

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/bk-info.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {},
                "match": ""
            }
        ]
    },
    "id": "info"
}
```

</details>

### Client

- New group transfer : only for the Uploader Client of the transfer
    - Only one source (Uploder) to multiple clients (Dowloaders) per group transfer
    - Parameters : 
        - "transfer_id" : string (mandatory) Name of the transfer
        - "files" : array<string> (mandatory) List of files full path to send
        - "src" : string (mandatory) Name of the source (Uploader) Client
        - "dests" : array<string> (mandatory) Names of the destinations Clients (Downloaders)
        - "protocol" : enum (mandatory) Choice of the protocol used for the transfer
            - SCP
            - BITTORRENT
            - RCLONE
        - "protocol_args" : json (optional/mandatory) Json of parameters for the protocol, they change depending of the protocol
            - SCP params
                - "user" : String (mandatory) Name of the username to use for the transfer
                - "use_password" : bool (default:false) Request password to the user (only for stand alone application)
            - BITTORRENT params
                - "port": int (mandatory) Listening port of the bittorent client
                - "rate_limit": int (default:-1) rate limit of the transfer in bytes/second, -1 for unlimited 
            - RCLONE params
                - "protocol": string (default:"http") RClone param to select protocol used, supported : "http", "sftp"
                - "user": string (mandatory for sftp only) username if using sftp
                - "rate_limit": string (default:"off") Rate limiter for the transfer, for 1 GiB put "1GiB" and "off" for unlimited
                - "port": int (default:8080) Port of the HTTP server in the source Client (Uploader) if using http
                - "refresh_rate": int (default:5) Seconds before RClone request transfer informations of transfering files
                - "simult_transfers": int (default:200) Number of allowed concurrent connection for a transfer
                - "transfer_threads": int (default:1) Number of threads that will write the file per file transfered
                - "checkers_threads": int (default:2) Number of threads that will Hash and check the file per file transfered
                - "chunk_size": string (default:"8GiB") Chunk to split each file, this will create a new connection for each chunk
                - "buffer_size": string  (default:"0") Buffer size allocated, for 1 GiB put "1GiB"
                - "use_mmap": bool (default:false) Use memory map
                - "checksum": bool (default:true) Check sum of the file once downloaded (or on flight)
    - "match": string (mandatory) The match must be equal to src parameter.

        
        - "rate_limit" : Integer, .

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/new-RClone-transfer.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {
                    "transfer_id": "transfer2",
                    "files": [
                        "/mnt/md1/small_32_block_0",
                        "/mnt/md1/small_32_block_1",
                        "/mnt/md1/small_32_block_2",
                        "/mnt/md1/small_32_block_3",
                        "/mnt/md1/small_32_block_4",
                        "/mnt/md1/small_32_block_5",
                        "/mnt/md1/small_32_block_6",
                        "/mnt/md1/small_32_block_7",
                        "/mnt/md1/small_32_block_8",
                        "/mnt/md1/small_32_block_9"
                    ],
                    "src": "client0",
                    "dests": [
                        "client2"
                    ],
                    "protocol": "RCLONE",
                    "protocol_args": {
                        "protocol": "http",
                        "rate_limit": "off",
                        "port": 8080,
                        "refresh_rate": 5,
                        "user": "username",
                        "simult_transfers": 200,
                        "transfer_threads": 1,
                        "checkers_threads": 2,
                        "chunk_size": "8GiB",
                        "buffer_size": "0",
                        "use_mmap": false,
                        "checksum": true
                    }
                },
                "match": "client0"
            }
        ]
    },
    "id": "new-transfer"
}
```

</details>

- Start transfer

Simply indicate the name of the transfer to apply the command to with "transfer_id" parameter and the Uploader client in the "match" option.

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/start-transfer.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {
                    "transfer_id": "transfer0"
                },
                "match": "client0"
            }
        ]
    },
    "id": "start-transfer"
}
```

</details>

- Pause transfer

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/pause-transfer.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {
                    "transfer_id": "transfer0"
                },
                "match": "client0"
            }
        ]
    },
    "id": "pause-transfer"
}
```

</details>

- Resume transfer

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/resume-transfer.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {
                    "transfer_id": "transfer0"
                },
                "match": "client0"
            }
        ]
    },
    "id": "resume-transfer"
}
```

</details>

- Cancel transfer

<details>
  <summary>Show example Code</summary>

```
{
    "_comment_post_command": "curl --header 'Content-Type: application/json' --header 'X-Answer-Port: 56789' --request POST --data @test1/commands/cancel-transfer.json http://localhost:3333/command",
    "data": {
        "modules": [
            {
                "data": {
                    "transfer_id": "transfer0"
                },
                "match": "client0"
            }
        ]
    },
    "id": "cancel-transfer"
}
```

</details>