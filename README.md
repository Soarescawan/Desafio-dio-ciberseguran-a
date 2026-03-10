# 🔐 Simulação de Ataque Brute Force com Kali Linux e Medusa

Projeto desenvolvido como desafio prático da DIO para demonstrar ataques de força bruta em ambiente controlado utilizando Kali Linux e Medusa.

⚠️ Todos os testes foram realizados em laboratório virtual para fins educacionais.

---

# 🖥️ Ambiente de Laboratório

Foram utilizadas duas máquinas virtuais no VirtualBox.

Máquina atacante:
Kali Linux

Máquina alvo:
Metasploitable 2

Configuração de rede:
Host-Only

IP da máquina alvo exemplo:

192.168.56.101

---

# 🛠 Ferramentas Utilizadas

- Kali Linux
- Medusa
- Nmap
- DVWA
- Metasploitable 2
- VirtualBox

---

# 🔍 Enumeração com Nmap

Primeiro foi realizado um scan para descobrir serviços ativos no alvo.

Comando:

nmap -sV 192.168.56.101

Serviços encontrados:

FTP  
HTTP  
SMB

---

# 💣 Ataque Brute Force FTP

Utilizando Medusa para testar múltiplas senhas no serviço FTP.

Comando:

medusa -h 192.168.56.101 -u msfadmin -P wordlist.txt -M ftp

Parâmetros:

-h alvo  
-u usuário  
-P lista de senhas  
-M módulo ftp

---

# 🌐 Ataque em Login Web DVWA

O DVWA foi utilizado para simular ataques de autenticação.

Passos:

1 Acessar DVWA pelo navegador  
2 Definir segurança como LOW  
3 Testar múltiplas tentativas de login

---

# 🖧 Password Spraying SMB

Teste de uma senha comum em vários usuários.

Comando:

medusa -h 192.168.56.101 -U users.txt -p 123456 -M smbnt

---

# 🛡 Medidas de Mitigação

Algumas formas de proteção contra ataques de força bruta:

- Limitar tentativas de login
- Implementar autenticação multifator
- Utilizar senhas fortes
- Monitorar logs de acesso
- Utilizar CAPTCHA em formulários

---

# 📚 Conclusão

Este laboratório demonstrou como ataques de força bruta funcionam e como sistemas vulneráveis podem ser comprometidos quando não possuem mecanismos de proteção adequados.

A prática também reforça a importância da segurança em serviços de autenticação.

---

# 👨‍💻 Autor

Projeto desenvolvido como desafio prático da plataforma DIO.
