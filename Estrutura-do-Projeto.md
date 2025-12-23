# Estrutura do Projeto

O projeto TP2 – Escola de Condução tem a seguinte organização:

```text
TP2-Escola-Conducao/
│
├── main.py           # Menu principal e integração de todos os módulos
├── models.py         # Classes principais (Aluno, Instrutor, Veículo, Aula)
├── crud_aluno.py     # Funções CRUD para gestão de alunos
├── crud_instrutor.py # Funções CRUD para gestão de instrutores
├── crud_veiculo.py   # Funções CRUD para gestão de veículos
├── crud_aula.py      # Funções CRUD para gestão de aulas
├── auth.py           # Sistema de login e autenticação
├── README.md         # Documentação do projeto
└── .git/             # Repositório Git local
```

markdown
Copiar código

## Breve descrição dos ficheiros

- **main.py**: Contém o menu principal e integra todos os módulos (CRUD e login).  
- **models.py**: Define as classes do sistema (Aluno, Instrutor, Veículo, Aula).  
- **crud_aluno.py**: Implementa operações de criar, listar, atualizar e remover alunos.  
- **crud_instrutor.py**: Implementa operações de criar e listar instrutores.  
- **crud_veiculo.py**: Implementa operações de adicionar e listar veículos.  
- **crud_aula.py**: Implementa operações de marcar, listar, atualizar e cancelar aulas.  
- **auth.py**: Controla o login e autenticação de utilizadores.  
- **README.md**: Contém informações gerais do projeto.  
- **.git/**: Diretoria de controlo de versões do Git.