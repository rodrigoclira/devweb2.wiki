# Configuração do Amazon Linux 2

1. Instalar Python3.8 

```bash
sudo amazon-linux-extras enable python3.8
sudo yum install -y python38
```

2. Instalação de pacotes para compilação de bibliotecas python
```bash
sudo yum install -y python38-devel libpq-devel gcc
```
3. Transferência do projeto para a AWS usando filezilla ou scp

[Transferência de arquivo usando Filezilla](https://github.com/rodrigoclira/devweb2/wiki/Configurando-o-Filezilla-para-transfer%C3%AAncia-de-arquivos) 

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

ou 

```
python manage.py runserver_plus --cert-file cert.crt 0.0.0.0:8000
```

caso esteja rodando a aplicação que exija o https. Em ambos os casos, a porta 8000 precisa estar liberada no Security Group. 


## Fontes: 

https://techviewleo.com/how-to-install-python-on-amazon-linux/

https://techviewleo.com/install-postgresql-12-on-amazon-linux/


