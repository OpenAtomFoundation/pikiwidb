# SBOM

- 文件：`bom.cyclonedx.json`
- 格式：CycloneDX JSON 1.5
- 对应项目版本：`v3.5.7-alpha-4-g788bb617`
- 生成时间（UTC）：`2026-12-14T07:51:11Z`
- 生成工具：`repository-sbom-generator 1.0`

## 覆盖范围

该 SBOM 包含仓库中 6 个 Go 模块的 `go.mod` 中声明的直接和间接依赖，并记录了项目元数据。

C++ 主程序的第三方依赖由 CMake/系统环境提供，当前仓库没有统一的锁文件，因此未猜测其具体版本。发布前如果在固定构建环境中完成构建，可再使用 Syft 等工具对构建目录生成补充 SBOM。

SBOM 中不包含密钥、令牌或本地绝对路径。
