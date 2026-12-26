# PostgreSQL 18 + pgvector + vchord（Windows x64）使用说明

本仓库的 GitHub Actions 会构建 Windows 64 位的 **pgvector** 和 **vchord** 扩展（适用于 PostgreSQL 18），并额外打包一份**已集成的 PostgreSQL**。

---

## 一、 构建产物（Artifacts）

在 Actions 运行记录页面的 **Artifacts** 下载：

- `pgvector-pg18-win64`
- `vchord-pg18-win64`
- `postgresql-18.7-4-win64-with-pgvector-vchord`


---

## 二、安装 pgvector 到已有数据库

1. 下载 `pgvector-pg18-win64` 并解压。
2. 将解压出的文件复制到 PostgreSQL 安装目录 `PGROOT` 的对应位置。

---

## 三、安装 vchord 到已有数据库

安装方式与 pgvector 相同。

1. 下载 `vchord-pg18-win64` 并解压。
2. 复制到 `PGROOT` 对应位置。

---

## 四、启动当前仓库的 PostgreSQL

以下假设 `PGROOT = D:\pgsql`，数据目录 `D:\pgsql\data`，日志 `D:\pgsql\postgres.log`。

```powershell
$PGROOT = "D:\pgsql"
```

### 1. 初始化

```powershell
& "$PGROOT\bin\initdb.exe" -D "$PGROOT\data" -U postgres -A scram-sha-256 -E UTF8 --locale=C -W
```

### 2. 启动

```powershell
& "$PGROOT\bin\pg_ctl.exe" -D "$PGROOT\data" -l "$PGROOT\postgres.log" start
```

### 3. 停止

```powershell
& "$PGROOT\bin\pg_ctl.exe" -D "$PGROOT\data" stop -m fast
```

### 4. 查看状态

```powershell
& "$PGROOT\bin\pg_ctl.exe" -D "$PGROOT\data" status
```

输出 `server is running (PID: xxx)` 即为运行中。

### 5. 重启

```powershell
& "$PGROOT\bin\pg_ctl.exe" -D "$PGROOT\data" -l "$PGROOT\postgres.log" restart -m fast
```

### 连接

```powershell
& "$PGROOT\bin\psql.exe" -h 127.0.0.1 -p 5432 -U postgres -d postgres
```
