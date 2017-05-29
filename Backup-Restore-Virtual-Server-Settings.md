Backup files are compatible with [Yulli Mur](http://yulli.cleanvoice.ru) program.
It contains all virtual server settings including channels, ACLs, users with certificates.

## Backup

```C#
// create backup for a server with id = 1
var server1 = instance.GetServer(1);

// backup to a file
server1.Keeper.Backup("mybackup.xml");

// or backup to a string
string xml = server1.Keeper.BackupToXml();
```

## Restore
```C#
// deploy previously created backup to a server with id = 2
var server2 = instance.GetServer(2);

// deploy from a file
server2.Keeper.Restore("mybackup.xml");

// or deploy from a string
string xml = File.ReadAllText("mybackup.xml");
string data = server2.Keeper.RestoreFromXml(xml);
```