### 1. Desenvolvimento de uma Nova Funcionalidade

```bash
git checkout develop
git checkout -b feature/nova-funcionalidade

* Desenvolva a Funcionalidade.
* Após terminar:

```bash
git checkout develop
git merge feature/nova-funcionalidade
git branch -d feature/nova-funcionalidade

