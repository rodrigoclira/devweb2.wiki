# Configuração do Amazon Linux 2

1. Instalar Python3.8 e o banco de dados Postgresql 12

```bash
sudo amazon-linux-extras enable python3.8
sudo yum install -y python38
```

2. Instalação de pacotes para compilação de bibliotecas python
```bash
sudo yum install -y python38-devel libpq-devel gcc
```
3. Transferência da projeto para a AWS usando filezilla ou scp

Criando um site no filezilla
![](https://i.imgur.com/XZ4yTMp.png)

Acessando o site e transferindo os arquivos
![](https://i.imgur.com/aiwYNI5.png)

4. Descompactação do pacote do projeto na pasta. Você pode usar o programa de linha de comando unzip . 

```
unzip NOME_PROJETO.zip
```

5. Criação de ambiente virtual e instalação de pré-requisitos

```bash
cd ~
python3.8 -m venv venv
source venv/bin/activate
cd NOME_PROJETO
pip3.8 install -r requirements.txt
```

7. Se você não tiver um banco, crie um através dos comandos do django
```bash
python3.8  manage.py migrate
python3.8  manage.py makemigrations
python3.8  manage.py createsuperuser
```

9. Inicializar a aplicação 
```bash
python3.8 manage.py runserver 0.0.0.0:8000
```
A porta 8000 precisa estar liberada no Security Group. 


## Extra

Atualizando o SQLITE no Amazon Linux 2. O django 3.x não suporta a versão do sqlite instalada no Amazon Linux 2. Para atualizar, baixe o pacote atualizado fedora  e instale-o na sua máquina. Depois disso será possível usar projetos com sqlite. 

```
wget https://kojipkgs.fedoraproject.org//packages/sqlite/3.9.0/1.fc21/x86_64/sqlite-3.9.0-1.fc21.x86_64.rpm
sudo yum install sqlite-3.9.0-1.fc21.x86_64.rpm -y
```


## Fontes: 

https://techviewleo.com/how-to-install-python-on-amazon-linux/

https://techviewleo.com/install-postgresql-12-on-amazon-linux/


