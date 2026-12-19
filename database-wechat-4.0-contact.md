database wechat contact
=======================

# table `ContactTagRelationTable`

```sql
CREATE TABLE "ContactTagRelationTable" (
    "uiID" INTEGER,
    "userName" TEXT,
    CONSTRAINT "userName_uiID" PRIMARY KEY ("userName", "uiID")
);
```

## `uiID`

Table `ContactTagTable` column `uiID`.

## `userName`

Table `Friend` column `userName`.

# table `ContactTagTable`

```sql
CREATE TABLE "ContactTagTable" (
    "nsName" TEXT,
    "tagIndex" INTEGER DEFAULT 0,
    "uiID" INTEGER PRIMARY KEY
);
```

## `nsName`

Tag string.

## `tagIndex`

TODO

## `uiID`

ROWID of table `ContactTagTable`.

# table `Friend`

```sql
CREATE TABLE "Friend" (
    "userName" TEXT PRIMARY KEY ON CONFLICT REPLACE,
    "type" INTEGER DEFAULT 0,
    "certificationFlag" INTEGER DEFAULT 0,
    "imgStatus" INTEGER DEFAULT 0,
    "encodeUserName" TEXT,
    "dbContactLocal" BLOB,
    "dbContactOther" BLOB,
    "dbContactRemark" BLOB,
    "dbContactHeadImage" BLOB,
    "dbContactProfile" BLOB,
    "dbContactSocial" BLOB,
    "dbContactChatRoom" BLOB,
    "dbContactBrand" BLOB,
    "_packed_DBContactTable" BLOB,
    "dbContactOpenIM" BLOB,
    "extFlag" INTEGER DEFAULT 0,
    "openIMAppid" TEXT,
    "dbContactEncryptSecret" BLOB,
    "typeExt" INTEGER DEFAULT 0,
    "primHashUserName" TEXT
);
```

## `userName`

Primary key, the protocol-level unique WeChat ID for the contact/group/account. `wxid_*` or non-`wxid_*` for normal user, `xxx@chatroom` for group, `gh_*` for official account, 

## `type`

Relationship bitmask.

|bit |description   |
|----|--------------|
|0  |you added them |
|1  |they added you |
|2  |appears in a group |
|3  |you blacklisted them   |
|6  |starred    |
|8  |deleted/Moments-blocked    |
|11 |pinned |

## `certificationFlag`

Verification/account-type flag

|value  |description|
|-------|-----------|
|0      |normal friend  |
|8      |公众号/订阅号/服务号   |
|24     |WeChat's own service account   |
|56     |official wechat team   |

The robust test is certificationFlag & 8.

## `imgStatus`

Avatar load/cache state for the contact.

## `encodeUserName`

Encoded form of the username, used at the protocol layer. In iOS dumps it commonly looks like vt_<hex>. It's an encoded name, not a reversible hash that yields a hidden `wxid_`.

## `dbContactLocal`

Locally stored contact info.

## `dbContactOther`

Additional contact info.

## `dbContactRemark`

```protobuf
syntax = "proto3";
message dbContactRemark {
    string nickname = 1;            // nickname, fallback display name
    string wechat_id = 2;           // current WeChat ID
    string alias = 3;               // preferred display name
    string alias_pinyin_full = 4;
    string alias_pinyin_capital = 5;
    string nickname_pinyin = 6;
    string unknown_7 = 7;
    string tags = 8;
}
```

## `dbContactHeadImage`

```protobuf
syntax = "proto3";
message dbContactHeadImage {
  uint32 status = 1;        // status
  string avatar_url = 2;    // avatar URL
  string avatar_hd_url = 3; // avatar HD/large URL
  string unknown_4 = 4;     // Frequently present but empty
}
```

## `dbContactProfile`

```protobuf
syntax = "proto3";
message Profile {
    int32 gender = 1;
    string country = 2;
    string state = 3;
    string city = 4;
    string signature = 5;
}
```

## `dbContactSocial`

Moments/social-graph related data

## `dbContactChatRoom`

```protobuf
syntax = "proto3";
message dbContactChatRoom {
    string members = 1;
    string creator = 2;
    int32 unknown_3 = 3;
    int32 unknown_4 = 4;
    int32 unknown_5 = 5;
    string room_info_xml = 6;
}
```

## `dbContactBrand`

公众号/服务号 specific data

## `_packed_DBContactTable`

WCDB's internal packed serialization of the whole contact object. Redundant with the individual dbContact* columns; ORM bookkeeping, not something to hand-parse.

## `dbContactOpenIM`

企业微信互通 (OpenIM) support: app id + serialized OpenIM-specific contact data	Present only in later schema variants.

## `extFlag`

Extra flag bits / extended type carried by newer clients. Version-dependent; treat as opaque bitmasks.

## `openIMAppid`

企业微信互通 (OpenIM) support: app id + serialized OpenIM-specific contact data	Present only in later schema variants.

## `dbContactEncryptSecret`

Encrypted/secret contact material from newer builds	Opaque; no documented offline decoding.

## `typeExt`

Extra flag bits / extended type carried by newer clients. Version-dependent; treat as opaque bitmasks.

## `primHashUserName`

TODO

# table `OpenIMContact`

```sql
CREATE TABLE "OpenIMContact" (
    "userName" TEXT PRIMARY KEY,
    "type" INTEGER DEFAULT 0,
    "certificationFlag" INTEGER DEFAULT 0,
    "imgStatus" INTEGER DEFAULT 0,
    "encodeUserName" TEXT,
    "dbContactLocal" BLOB,
    "dbContactOther" BLOB,
    "dbContactRemark" BLOB,
    "dbContactHeadImage" BLOB,
    "dbContactProfile" BLOB,
    "dbContactSocial" BLOB,
    "dbContactChatRoom" BLOB,
    "dbContactBrand" BLOB,
    "extFlag" INTEGER DEFAULT 0,
    "openIMAppid" TEXT,
    "dbContactOpenIM" BLOB,
    "dbContactEncryptSecret" BLOB,
    "typeExt" INTEGER DEFAULT 0,
    "primHashUserName" TEXT
);
```

columns identical to table `Friend`.

# table `QQContact`

```sql
CREATE TABLE "QQContact" (
    "UsrName" TEXT NOT NULL PRIMARY KEY ON CONFLICT REPLACE,
    "Uin" INTEGER DEFAULT 0,
    "Type" INTEGER DEFAULT 0,
    "Sex" INTEGER DEFAULT 0,
    "Age" INTEGER DEFAULT 0,
    "ImgKey" INTEGER DEFAULT 0,
    "ExtKey" INTEGER DEFAULT 0,
    "ImgKeyLast" INTEGER DEFAULT 0,
    "ExtKeyLast" INTEGER DEFAULT 0,
    "CreateTime" INTEGER DEFAULT 0,
    "ConIntRes1" INTEGER DEFAULT 0,
    "ConIntRes2" INTEGER DEFAULT 0,
    "ConIntRes3" INTEGER DEFAULT 0,
    "NickName" TEXT,
    "Email" TEXT,
    "Mobile" TEXT,
    "Address" TEXT,
    "Sign" TEXT,
    "birthday" TEXT,
    "FullPY" TEXT,
    "ShortPY" TEXT,
    "Img" TEXT,
    "ConRemark" TEXT,
    "ConRemark_PYShort" TEXT,
    "ConRemark_PYFull" TEXT,
    "ConStrRes1" TEXT,
    "ConStrRes2" TEXT,
    "ConStrRes3" TEXT
);
```
