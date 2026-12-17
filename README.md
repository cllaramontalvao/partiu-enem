<h1 align="center">
  <img src="https://capsule-render.vercel.app/api?type=transparent&height=100&text=Partiu%20ENEM&fontSize=65&fontColor=2563EB&fontAlignY=50" alt="Partiu ENEM">
</h1>

<p align="center">
  <strong>Instituto Federal de Sergipe (IFS)</strong>
</p>

<p align="center">
  <strong>Desenvolvedoras:</strong><br>
  Maria Clara Montalvão e Stefany Vitoria Bastos
</p>

---

## Sobre o projeto

O Partiu ENEM é um projeto desenvolvido como Trabalho de Conclusão de Curso (TCC) no Instituto Federal de Sergipe (IFS), com o objetivo de auxiliar estudantes na preparação para o Exame Nacional do Ensino Médio (ENEM).

A plataforma permite que os estudantes pratiquem questões, acompanhem seu desempenho e participem de um ranking. Os professores também possuem uma área própria para gerenciar as questões disponibilizadas no sistema.

## Funcionalidades

- Cadastro e login de estudantes;
- Escolha de nickname para o ranking;
- Busca e resolução de questões do ENEM;
- Acompanhamento do desempenho dos estudantes;
- Ranking geral e por área de conhecimento;
- Área de acesso para professores e coordenadores;
- Cadastro, edição, exclusão e importação de questões.

## Tecnologias utilizadas

![HTML](https://img.shields.io/badge/HTML-2563EB?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-2563EB?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-2563EB?style=for-the-badge&logo=javascript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-2563EB?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-2563EB?style=for-the-badge&logo=mysql&logoColor=white)

## Como executar o projeto

1. Instale o WampServer ou XAMPP com PHP 8.2 ou superior.
2. Coloque a pasta `partiu-enem` dentro de `www` (WampServer) ou `htdocs` (XAMPP).
3. Inicie o Apache e o MySQL.
4. No phpMyAdmin, crie um banco chamado `partiu_enem_local` e importe o arquivo `banco.sql`.
5. Caso necessário, copie `configBanco.exemplo.php` para `configBanco.local.php` e ajuste os dados da conexão.
6. Acesse `http://localhost/partiu-enem/` pelo navegador.
7. Na tela de login, configure o primeiro coordenador do sistema.

## Hospedagem

Para publicar o projeto, é necessário utilizar uma hospedagem com suporte a PHP e MySQL ou MariaDB. As instruções completas estão no arquivo `LEIA-ME.md`.

O banco de dados desta versão começa vazio. Os dados de acesso e as senhas do banco não devem ser publicados no GitHub.

## Objetivo do projeto

O Partiu ENEM busca tornar a preparação para o ENEM mais acessível e dinâmica, incentivando a prática de questões e permitindo que os estudantes acompanhem sua evolução durante os estudos.

---

<p align="center">
  Instituto Federal de Sergipe — IFS | 2026
</p>
