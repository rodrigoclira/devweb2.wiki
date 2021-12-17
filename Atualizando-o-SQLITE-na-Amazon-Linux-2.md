# Atualizando o SQLITE no Amazon Linux 2.

O django 3.x não suporta a versão do sqlite instalada no Amazon Linux 2. Para atualizar, baixe o pacote atualizado fedora  e instale-o na sua máquina. Depois disso será possível usar projetos com sqlite. 

```
wget https://kojipkgs.fedoraproject.org//packages/sqlite/3.9.0/1.fc21/x86_64/sqlite-3.9.0-1.fc21.x86_64.rpm
sudo yum install sqlite-3.9.0-1.fc21.x86_64.rpm -y
```