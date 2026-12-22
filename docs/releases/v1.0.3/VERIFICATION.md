# v1.0.3 发布验证记录


## 复核命令

从仓库根目录运行：

```bash
python -B tools/publication/render_award_status.py --check
python -B tools/publication/check_markdown_links.py . --format text
python -B tools/publication/generate_sbom.py --check
python -B tools/publication/audit_release.py --root . --strict
python -B tools/publication/verify_media.py --root .
python -B -m unittest discover -s tests_public -p "test_*.py" -v
python -B examples/offline_demo/run_demo.py
gitleaks dir . --config .gitleaks.toml --redact=100 --no-banner
gitleaks git . --config .gitleaks.toml --redact=100 --no-banner
```

两套前端继续使用随仓锁文件复核：

```bash
cd workstation_frontend_public
npm ci
npm run build

cd embodied_brain/ros2_ws/src/my_robot_dashboard/frontend
corepack enable
corepack prepare pnpm@9.12.3 --activate
pnpm install --frozen-lockfile
pnpm run build
```

## 公开版校验

已检查竞赛成绩、仓库内文档链接、媒体清单、SPDX 与公开文件边界。技术演示的验证范围见[实机画廊](../../gallery.md)。
