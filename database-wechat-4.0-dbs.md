database wechat databases
=========================

# file `Documents/LocalInfo.data`

Protobuf data of login account info.

# database `Documents/*/DB/WCDB_Contact.sqlite`

The core SQLite database file for contact information.

# database `Documents/*/DB/MM.sqlite`

The main chat-message database.

# database `Documents/*/DB/message_*.sqlite`

The chat data.

Tables start with `Chat_<32 char hex>` and `ChatExt2_<32 char hex>` are the message tables, where `<32 char hex>` is the MD5 of the counterpart's WeChat ID (`wxid_*`, `xxx@chatroom`, `gh_*`).
