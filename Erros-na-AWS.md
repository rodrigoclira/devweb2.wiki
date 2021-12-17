
Nas seções abaixos são apresentados alguns erros comuns na AWS.

## Erro (deterministic=True) Not Supported (SQLITE)

Ao executar a aplicação é exibido uma tela com um trace de execução e é indicado que houve um erro no SQLITe relacionado ao deterministic=True. Nesse caso, uma possível solução é atualizar no arquivo fonte do django para a que a variável deterministic seja False. 

Acesse ao caminho do arquivo 'sqlite3/base.py', por exemplo: 

```
/home/ec2-user/venv/lib/python3.8/site-packages/django/db/backends/sqlite3/base.py
```
Em seguida, procure na linha 217 (ou próxima dela) a seguinte estrutura


```             conn.create_function,
                deterministic=True,
            )
````

mude o valor de deterministic para False, como abaixo

```             conn.create_function,
                deterministic=False,
            )
````