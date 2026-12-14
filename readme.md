# 🛡️ Simulação de Malware com Python — Ransomware e Keylogger

Projeto desenvolvido como parte do desafio prático do **Santander Bootcamp Cybersecurity**, oferecido pela [Digital Innovation One (DIO)](https://www.dio.me/).

O objetivo é explorar, em ambiente controlado e com finalidade educacional, o funcionamento de duas categorias de malware: **Ransomware** e **Keylogger**, utilizando Python para reproduzir conceitos fundamentais de criptografia, captura de eventos de teclado e comunicação entre aplicações.

Além da implementação prática, o projeto apresenta uma análise dos riscos envolvidos e das principais estratégias de prevenção e defesa.

---

## 🎯 Objetivos

- Compreender o funcionamento de ransomware e keyloggers.
    
- Explorar mecanismos de criptografia e descriptografia de arquivos.
    
- Desenvolver scripts Python para captura e registro de eventos de teclado.
    
- Estudar a comunicação entre aplicações utilizando SMTP.
    
- Identificar riscos associados a essas ameaças.
    
- Documentar estratégias de prevenção, detecção e mitigação.
    

## 🧰 Tecnologias utilizadas

|Tecnologia|Aplicação|
|---|---|
|Python|Desenvolvimento dos scripts|
|Cryptography (Fernet)|Criptografia e descriptografia|
|Pynput|Monitoramento de eventos de teclado|
|Smtplib|Estudo de comunicação por e-mail|
|Visual Studio Code|Desenvolvimento e execução|
|Git e GitHub|Versionamento e documentação|

---

## 🔐 1. Ransomware Simulado

O primeiro experimento consiste na implementação de um ransomware simplificado, utilizando a biblioteca Cryptography e o mecanismo Fernet.

### Funcionamento

O desenvolvimento contempla as seguintes etapas:

1. Geração de uma chave criptográfica.
    
2. Armazenamento da chave em arquivo local.
    
3. Identificação dos arquivos presentes no diretório de testes.
    
4. Leitura e criptografia dos arquivos.
    
5. Substituição do conteúdo original pelos dados criptografados.
    
6. Geração de uma mensagem simulada de resgate.
    

### Recuperação dos arquivos

Foi desenvolvido um segundo script para realizar a descriptografia dos arquivos, utilizando a chave gerada anteriormente.

Essa etapa permite observar a importância do gerenciamento e armazenamento seguro das chaves criptográficas.

### Resultados

- Geração e armazenamento de chave criptográfica.
    
- Criptografia dos arquivos de teste.
    
- Recuperação dos arquivos por meio da descriptografia.
    
- Geração automática de uma mensagem simulada de resgate.
    

---

## ⌨️ 2. Keylogger Simulado

O segundo experimento explora o funcionamento de um keylogger utilizando a biblioteca Pynput.

O script monitora eventos de teclado e registra as entradas em um arquivo de texto.

### Funcionalidades exploradas

- Captura de eventos de teclado.
    
- Identificação de caracteres convencionais.
    
- Tratamento de teclas especiais.
    
- Representação de eventos como Enter, Espaço e Backspace.
    
- Registro das informações em arquivo `.txt`.
    

### Armazenamento

Os eventos registrados são armazenados localmente em `log.txt`, permitindo observar como diferentes entradas podem ser representadas e organizadas.

### Comunicação por e-mail

Como extensão do experimento, foi estudada a integração com servidores SMTP utilizando a biblioteca nativa `smtplib`.

A implementação explora os conceitos de conexão, autenticação, negociação TLS e preparação de mensagens para transmissão.

A integração foi abordada como etapa complementar de estudo, sem validação de envio efetivo de mensagens.

---

## 🧪 3. Ambiente de testes

Os experimentos foram realizados em ambiente local, utilizando arquivos e entradas artificiais criados exclusivamente para fins educacionais.

Os testes foram direcionados à observação dos comportamentos implementados, sem utilização de informações reais de terceiros.

O ambiente de desenvolvimento utilizado foi o Visual Studio Code, com execução dos scripts por meio do interpretador Python.

---

## 📸 4. Evidências

O desenvolvimento foi documentado por meio de capturas de tela do ambiente de programação, apresentando:

- Implementação dos scripts de criptografia e descriptografia.
    
- Geração e armazenamento da chave criptográfica.
    
- Execução do ransomware simulado.
    
- Recuperação dos arquivos de teste.
    
- Implementação do keylogger.
    
- Registro dos eventos de teclado em arquivo de texto.
    
- Organização dos arquivos e diretórios do projeto.
    

As evidências demonstram as etapas práticas realizadas durante o desenvolvimento.

---

## 🛡️ 5. Medidas defensivas

O estudo dessas ameaças também permite compreender a importância de mecanismos de proteção.

### Proteção contra ransomware

- Realizar backups periódicos e manter cópias isoladas.
    
- Utilizar soluções antivírus e proteção de endpoints.
    
- Manter sistemas e aplicações atualizados.
    
- Restringir permissões de acesso aos arquivos.
    
- Monitorar alterações suspeitas no sistema de arquivos.
    
- Evitar a execução de arquivos provenientes de fontes desconhecidas.
    

### Proteção contra keyloggers

- Monitorar processos e aplicações em execução.
    
- Utilizar ferramentas de proteção contra malware.
    
- Verificar permissões concedidas aos programas.
    
- Evitar instalações de fontes não confiáveis.
    
- Utilizar autenticação multifator.
    
- Manter o sistema operacional atualizado.
    

### Conscientização

A prevenção também depende do usuário. Reconhecer mensagens fraudulentas, links suspeitos, anexos desconhecidos e solicitações indevidas de credenciais é fundamental para reduzir os riscos.

---

## 📚 6. Referências

- [Python — Documentação Oficial](https://docs.python.org/3/)
    
- [Cryptography — Documentação Oficial](https://cryptography.io/)
    
- [Pynput — Python Package](https://pypi.org/project/pynput/)
    
- [Smtplib — Documentação Oficial](https://docs.python.org/3/library/smtplib.html)
    
- [GitHub — Documentação](https://docs.github.com/)
    

---

## 🎓 7. Aprendizados

A realização deste projeto proporcionou contato prático com conceitos importantes de segurança da informação e desenvolvimento em Python.

Entre os principais aprendizados estão:

- Aplicação de criptografia simétrica.
    
- Manipulação e recuperação de arquivos.
    
- Monitoramento de eventos de teclado.
    
- Manipulação de arquivos e registros.
    
- Fundamentos de comunicação SMTP e TLS.
    
- Identificação de riscos e aplicação de medidas defensivas.
    

O projeto reforça que compreender o funcionamento de ameaças digitais é uma etapa importante para desenvolver mecanismos de proteção mais eficientes.

---

## ⚠️ Aviso

Este projeto possui finalidade exclusivamente educacional. Os experimentos foram desenvolvidos para estudo em ambiente controlado e não devem ser utilizados para comprometer sistemas, capturar informações de terceiros ou executar atividades sem autorização.

---

**Desenvolvido por Vitor Silva**

_Santander Bootcamp Cybersecurity — Digital Innovation One (DIO)_