database apple iphone backup
============================

# table `Files`

```sql
CREATE TABLE "Files" (
    "fileID" TEXT PRIMARY KEY,
    "domain" TEXT,
    "relativePath" TEXT,
    "flags" INTEGER,
    "file" BLOB
);
```

## `fileID`

Unique identifier and the actual filename used inside the backup. The stored object is normally at "<first two characters>/<fileID>", for example 3d/3d0d.... It is generally derived as lowercase hexadecimal SHA1(domain + "-" + relativePath).

## `domain`

The backup domain owning the item, indicating where relativePath starts. Examples: HomeDomain, CameraRollDomain, MediaDomain, KeychainDomain, SystemPreferencesDomain, or AppDomain-<bundle-id>.

## `relativePath`

Path of the original item relative to its domain. Example: Library/SMS/sms.db. Combine the domain and this path to reconstruct or locate the original logical path.

## `flags`

Item type.
|value  |description    |
|-------|---------------|
|1      |regular file   |
|2      |directory      |
|4      |symbolic link  |

## `file`

A binary property list, usually an NSKeyedArchiver archive containing per-item metadata rather than the file's contents.

| Key | Type | Description |
|-----|------|-------------|
| `$archiver` | string | Archiver identifier, typically `"NSKeyedArchiver"` |
| `$objects` | array | Array of archived objects |
| `$top` | dict | Root object reference, e.g., `{"root": <ref>}` |
| `$version` | int | Archive version number |

| Key | Type | Description |
|-----|------|-------------|
| `Birth` | date | File creation time (birth time) |
| `LastModified` | date | Last modification time |
| `LastStatusChange` | date | Status change time (ctime) |
| `Size` | int/long | File size in bytes |
| `InodeNumber` | int | Inode number |
| `Mode` | int | File mode (permission bits + type) |
| `UserID` | int | Owner UID |
| `GroupID` | int | Group GID |
| `Flags` | int | BSD flags |
| `LinkCount` | int | Hard link count |
| `DeviceID` | int | Device ID |
| `LinkTarget` | string | Symlink target path (symlinks only) |
| `ExtendedAttributes` | dict | Extended attributes (xattrs) |
| `Compression` | int | Compression type (0 = uncompressed) |
| `EncryptionKey` | data | File-level encryption key (if enabled) |
