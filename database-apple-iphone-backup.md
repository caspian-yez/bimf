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
