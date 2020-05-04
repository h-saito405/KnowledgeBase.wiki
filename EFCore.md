## Migration

* Add-Migration yyyyMMdd
* Update-Database

## Reset Migrations

* SSMSで __EFMigrationsHistory テーブルを削除
* プロジェクトからMigrationsフォルダを削除
* Add-migration Initial
* Update-database

## リバースエンジニアリング

NuGet パッケージマネージャーコンソール

`
Scaffold-DbContext "Server=(local);Database=TestDB;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models\DBEntity -force
`

* `Models\DBEntity` : 出力先
* `-force` : 上書き

`
Scaffold-DbContext "Server=golfup-dev.database.windows.net;Database=GolfUp;User ID=golfup-admin;Password=asdf-1234;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models\Entities\DBEntities -force
`

 [Reverse Engineering Existing Databases](https://wildermuth.com/2017/12/20/Reverse-Engineering-Existing-Databases-in-Entity-Framework-Core-2) 