# Integrações Salesforce, portais com login único e Genesys (vitrine)

Automações que levam dados de sistemas corporativos para onde a operação precisa deles, sem cópia manual.

> Código-fonte privado (desenvolvido para uma operação real). Este repositório descreve o que cada integração faz e como, sem dados reais.

## Integrações

**Baixa de relatórios de sete portais**: o Playwright baixa dois relatórios em Excel de cada portal, todos ao mesmo tempo. O login único corporativo (Azure AD) é feito uma vez e a sessão é compartilhada entre os portais.

**Extrator Salesforce**: mantém o login ativo e baixa a cada 25 minutos o relatório de acompanhamento de casos em CSV, copiando para a pasta do OneDrive de quem usa os dados.

**Salesforce → interações no Genesys**: cada caso de classificação vira uma interação de e-mail no Genesys, com um botão que abre o caso no Salesforce. Assim o Genesys passa a medir o tempo de tratamento e a ocupação dessa atividade. Tem modo de teste (dry-run) antes de executar, gerador de filas e skills, rotina de limpeza e um documento de escopo para os gestores.

**Dashboard de classificadores**: Python e Pandas geram um dashboard em HTML a partir do CSV do Salesforce e da planilha de dimensionamento, no lugar das consultas Power Query do Excel.

**Outros RPAs**: abertura de chamados em massa no portal de serviços (a planilha recebe de volta o número gerado) e gerador de cartas em Word com saída em PDF, distribuído como .exe.

## Vitrines individuais

[omd-interacoes](https://github.com/raylandersilva/omd-interacoes) · [salesforce-interacoes-genesys](https://github.com/raylandersilva/salesforce-interacoes-genesys) · [bko-extrator-rpa](https://github.com/raylandersilva/bko-extrator-rpa)

## Fluxos

![Três integrações: Salesforce para dashboard, casos para interações no Genesys e portais com login único](imagens/integracoes.png)

## Stack

Python · Playwright · Pandas · Salesforce · Azure AD (SSO) · API do Genesys Cloud · OneDrive e Excel · PyInstaller
