### Com banco de dados (branch `main`)
 
1. Configure os parâmetros de conexão em `database/conexao.py` (usuário, senha, host, porta, nome do banco).
2. Execute `database/bd.sql` no seu PostgreSQL para criar as tabelas.
3. Execute `database/insertions.sql` para popular o banco com dados de exemplo.
4. Na raiz do projeto, rode:
```
   python app.py
```
 
### Sem banco de dados (branch `add/interface`)
 
1. Rode `git checkout add/interface`.
2. Os DAOs passam a usar listas em memória (mock) em vez do banco.
3. Na raiz do projeto, rode:
```
   python app.py
```
 