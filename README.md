# week01 · Docker provider 第一个工作流

> 计划真身：Obsidian terraform_3月备考/weeks/week01-IaC概念与第一个项目.md
> 环境：WSL Terraform 1.15.9；2026-12-30 init+plan 已验证跑通

## 你接着跑（从第 3 步开始，前两步 AI 已验证）

1. terraform apply            # 交互输 yes；然后 docker ps 看 week01-nginx 在跑
2. curl localhost:8180       # nginx 欢迎页
3. terraform apply            # 第二次应显示 No changes（幂等体感）
4. 把 external 8080 改成 9090 → terraform plan   # 观察是原地更新还是重建？为什么？
5. terraform destroy         # docker ps 确认没了
6. 打开 terraform.tfstate     # 看"账本"里到底存了什么
