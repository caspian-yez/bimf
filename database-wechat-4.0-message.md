database wechat message
=======================

# table `ChatExt2_<32 char hex>`

```sql
CREATE TABLE "ChatExt2_<32 char hex>" (
    "ConIntRes1" INTEGER DEFAULT 0,
    "ConIntRes2" INTEGER DEFAULT 0,
    "ConIntRes3" INTEGER DEFAULT 0,
    "ConStrRes1" TEXT,
    "ConStrRes2" TEXT,
    "ConStrRes3" TEXT,
    "MesLocalID" INTEGER PRIMARY KEY,
    "msgFlag" INTEGER DEFAULT 0,
    "MsgIdentify" TEXT,
    "MsgSource" TEXT,
    "WCDB_CT_MsgSource" INTEGER DEFAULT NULL
);
```

## `ConIntRes1`

TODO

## `ConIntRes2`

TODO

## `ConIntRes3`

TODO

## `ConStrRes1`

TODO

## `ConStrRes2`

TODO

## `ConStrRes3`

TODO

## `MesLocalID`

Table `Chat_*` column `MesLocalID`.

## `msgFlag`

TODO

## `MsgIdentify`

TODO

## `MsgSource`

TODO

## `WCDB_CT_MsgSource`

TODO

# table `Chat_<32 char hex>`

```sql
CREATE TABLE "Chat_<32 char hex>" (
    "CreateTime" INTEGER DEFAULT 0,
    "Des" INTEGER,
    "ImgStatus" INTEGER DEFAULT 0,
    "MesLocalID" INTEGER PRIMARY KEY AUTOINCREMENT,
    "Message" TEXT,
    "MesSvrID" INTEGER DEFAULT 0,
    "Status" INTEGER DEFAULT 0,
    "TableVer" INTEGER DEFAULT 1,
    "Type" INTEGER,
    "WCDB_CT_Message" INTEGER DEFAULT NULL
);
```

## `CreateTime`

Message creation unix timestamp in seconds.

## `Des`

Direction.

|value|description|
|-----|-----------|
|0  |sent by this wechat account    |
|1  |received   |

## `ImgStatus`

Image/Media Download Status

## `MesLocalID`

Local message ID, ROWID in sqlite database.

## `Message`

Message content (text or XML, potentially zstd-compressed).

## `MesSvrID`

Server-side message ID.

## `Status`

Message status.

|value|description|
|-----|-----------|
|3  |sent   |
|4  |received   |

## `TableVer`

The table schema version number for this `Chat_<32 char hex>` table.

## `Type`

Message type.

|value|description|
|-----|-----------|
|1  |Plain text |
|3  |Image  |
|34 |Voice message  |
|43 |Video  |
|47 |Emoji/Sticker  |
|48 |Location   |
|49 |Shared content (links, files, red packets, or transfers)   |

## `WCDB_CT_Message`

Compression type.

|value|description|
|-----|-----------|
|0  |uncompressed   |
|2  |zstd compression, needs dictionary storage for decompression   |

zstd related: https://github.com/BlueMatthew/WechatExporter/issues/202
