## O que é o Gitflow?

O Gitflow é uma estratégia de gerenciamento de ramificações (branches) no Git que organiza o fluxo de desenvolvimento de software de maneira estruturada e previsível.
Ele foi popularizado por Vincent Driessen e é especialmente útil em projetos que têm ciclos de lançamento regulares.

O Gitflow define regras específicas sobre quando e como criar branches, tornando o processo de desenvolvimento mais organizado, colaborativo e seguro.

## Principais Branches no Gitflow

`* main`
Contém sempre a última versão de produção. Tudo que está aqui é estável.

`* develop`
Contém o código em desenvolvimento. Novos recursos (features) são integrados aqui antes de serem enviados para a produção.



### Branches de Suporte:

`* feature/*` – Para desenvolver novas funcionalidades.

`* release/*` – Para preparar uma nova versão de produção.

`* hotfix/*` – Para corrigir rapidamente problemas encontrados em produção.


![Git Flow image](https://github.com/user-attachments/assets/99c5ecd2-8de9-48df-a83e-20940207fe59)
