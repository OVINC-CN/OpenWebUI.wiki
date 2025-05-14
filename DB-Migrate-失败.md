由于官方版本和二开版本都有对 DB Migrate，会导致两个版本的最终 DB 版本不一致，如果在容器启动过程中，发现有 Migration 相关的报错，请参考此文档获取解决方案

## 提 ISSUE 寻求开发者帮助

### 获取当前 DB 版本

进入 DB 中，执行命令 `SELECT * FROM alembic_version LIMIT 1;`
记录下 version_num

### 确定升级版本

确定是从哪个版本的官方镜像升级到二开镜像的哪个版本，例如从官方 0.6.5 升级到二开 0.6.6.1 

### 创建 ISSUE

ISSUE 模板如下

```
version_num: 9f0c9cd09105
使用的官方版本: 0.6.5
使用的二开版本：0.6.6.1
```

## 自行处理

自行处理有风险，请注意备份数据

### Migration 路线图

其中右侧的为二开版本增加的 Migration

<img width="602" alt="image" src="https://github.com/user-attachments/assets/06c77d0c-53c7-4de8-a833-9de85b17613f" />

### 主要命令

```bash
# 让 DB 认为自己是某个版本
alembic stamp <version>
```

```
# 让 DB 更新到某个版本
alembic upgrade <version>
```

通过对比当前的 DB 版本和 Migration 路线图，确认需要 Migrate 的版本，并使用 `stamp` 命令回到最近的一个已 Migrate 版本，然后使用 `upgrade` 完成相关 DB 变更，最后，使用 `stamp` 命令将 DB 标记为最新版本

### 举个例子

如果你是从官方 0.6.6 版本升级到二开版本的，此时你已经 Migrate 的有 `3781` 和 `9f0c` 这两个版本，缺少了所有的二开版本的 Migration，此时应该 `stamp` 到 `3781`，然后 `upgrade` 到 `1403`，最后再 `stamp` 到 `9f0c`