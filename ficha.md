---
title: "Recolha de Informações na Internet (OSINT)"
subtitle: "Ficha de Exercícios 02 – Testes de Penetração e Desenvolvimento de Exploits"
author: "Gonçalo Candeias Amaro"

institution: "Instituto Politécnico de Beja"
school: "Escola Superior de Tecnologia e Gestão"
degree: "Mestrado em Engenharia de Cibersegurança e Cibercrime"
course: "Testes de Penetração e Desenvolvimento de Exploits"
supervisor: "Rui Silva"
location: "Beja"
year: "2026"
---

# TPDE - 02
## Ficha de OSINT

### 1.

_Open Source Intelligence_ é o nome dado à recolha sistemática, validação e análise de informação aberta e disponível, com o objetivo de produzir conhecimento útil para determinados objetivos... dos quais fazem parte avaliações de exposição, operações defensivas e ciberataques.

No contexto de segurança ofensiva, como o objetivo é o _pentesting_ autorizado para "achar os buracos a tapar", temos de preparar uma ofensiva. Para tal, quanto mais relevante, validada e contextualizada for a informação recolhida, melhor. Recolha de relações, contactos, páginas e presença, redes sociais (locais e publicações), informações legais, moradas... tudo isto serve para o desenho de um ataque individualizado.

### 2.

Devemos visar todas as opções disponíveis dentro do universo de fontes abertas. Vamos bisbilhotar os sites institucionais da empresa (para sacar atividade, contactos, colaboradores e projetos), redes sociais (para ver funções, ligações e interesses), ofertas de emprego (que muitas vezes descaiem-se sobre tecnologias internas) e registos públicos como WHOIS e DNS (para caracterizar domínios e infraestrutura).

Quando tudo o que estiver à vista for recolhido, usamos técnicas como _Google dorking_ em motores de pesquisa como o Google, DuckDuckGo (ou Yandex ou Baidu, se for "das outras esferas de influência") para tentar especializar a nossa busca e consequente recolha.

Depois passamos para a "coscuvilhice avançada", cruzando _nicknames_, _usernames_, _emails_ e consultando bases de dados públicas ou indexadores como o Shodan (que já foi lá espreitar os _banners_ por nós).

### 3.

Como "coscuvilheiro" e "bisbilhoteiro" que sou, depois de episódios em que a vontade de vingança é superior à lógica, já conhecia o **Sherlock** (e a sua _fork_, **Maigret**).

Precisávamos de uma terceira, para a qual podemos escolher o **Shodan**, _como apresentado pelo prof. Rui Silva_. Facilita muito quando avançamos para alvos coletivos e para a "bisbilhotice avançada".

Convém não esquecer as ferramentas base de infraestrutura (`nmap`, `nslookup`, Amass, Subfinder) quando a investigação sair das redes sociais.

### 4.

Esta aqui confesso que precisei de ajuda. Não sou propriamente o mais ético que vão encontrar; se houvesse um botão que me desse dinheiro em troca de uma vida humana aleatória (e não fosse considerado homicídio ou punível por lei), eu criava um _auto-clicker_.

**No entanto**, vamos pela lógica (e pela lei, _claro_).

Estar publicamente acessível não significa que seja _free real-estate_: o tratamento de dados pessoais públicos continua sujeito a regras de proteção de dados.

Temos de ter um objetivo definido, respeitar o âmbito autorizado, minimizar o que recolhemos, confirmar a exatidão dos factos, guardar a informação de forma segura e não a divulgar sem necessidade.

Quanto a descartar informação íntima ou sensível que não ajude no trabalho: se descobrirmos uma amante, o facto de "social engineering" estar no âmbito não é um cheque em branco.

### 5.

**`"@ipbeja.pt" site:ipbeja.pt`**

**IPBeja - Instituto Politécnico de Beja**

[https://www.ipbeja.pt](https://www.ipbeja.pt)

> Os (as) interessados (as) deverão manifestar o seu interesse através do envio de candidatura para: **srv.secpres@ipbeja.pt** até 17 de novembro de 2026.

**`"cibersegurança" filetype:pdf`**

**SEGURANÇA E DEFESA DO CIBERESPAÇO - Portal do IDN**

[https://www.idn.gov.pt/pt/publicacoes/idnbrief/Documents/2022/IDN%20brief%20julho%202022_TextoIntegral.pdf](https://www.idn.gov.pt/pt/publicacoes/idnbrief/Documents/2022/IDN%20brief%20julho%202022_TextoIntegral.pdf)

> _A cibersegurança está intrinsecamente ligada ao digital, que é, na atualidade, uma das expressões mais significativas do engenho do ser humano. Importa, por isso, medir como é que a emergência de novas tecnologias impacta a segurança do ciberespaço._

### 6.

**`whois cm-evora.pt`**

- **Entidade gestora (_Registry_ / TLD `.pt`)**: Associação DNS.PT (`whois.dns.pt`)
- **Titular / Admin**: Município de Évora
- **Criação**: 24/07/1997 00:00:00 (expira a 07/10/2031)
- **País**: Portugal (`Country Code: PT`)
- **TLD**: `.pt`

Contactos:

- **Do titular (Município de Évora)**: não aparecem emails nem telefones no output do `whois.dns.pt`, apenas a morada postal (`Praça do Sertório, 7000-506 Évora`).
- **Da entidade gestora do `.pt` (Associação DNS.PT)**: `luisa@dns.pt` (administrativo), `assis.guerreiro@dns.pt` (técnico), telefone `(+351) 211308200`, fax `(+351) 211312720` e morada em Lisboa.

### 7.

> [https://www.linkedin.com/in/pedromiguelcarneiro/](https://www.linkedin.com/in/pedromiguelcarneiro/)

Pedro M. Carneiro
Braga, Portugal

Ligações institucionais:

- CNCS
- Instituições de ensino superior: IPVC, ISEP, ISAG, ISLA, IPP
- Cruz Vermelha Portuguesa

Áreas e interesses evidenciados no perfil:

- Cibersegurança, auditoria e conformidade (ISO 27001, NIS2, NIST CSF 2.0)
- Proteção de dados e privacidade
- Ensino e formação

O perfil dele é super _curated_. Para aprofundar a análise (ou explorar algo de facto tangível, se _social engineering_ fosse o objetivo), seria necessário cruzar estas declarações com outras fontes públicas fora do LinkedIn.

### 8.

Ah, sim... a clássica MegaCorpOne da Offensive Security. _Really imaginative._

**Metodologia de recolha:**

- **Ferramenta**: Google (_dorking_ direto nos motores de pesquisa).
- **Pesquisas**: `site:megacorpone.com`, `site:megacorpone.com "@megacorpone.com"` e `site:megacorpone.com jobs`.

Uma empresa ~~fictícia~~ americana. Se pedissem ao ChatGPT para inventar uma, seria parecida. Foca-se no que é o atual _core_ da escrita de ficção popular americana: _nanotech_ com foco na saúde, eletrónica e, obviamente, aplicações militares.

Localiza-se em Rachel (quer se considere uma _town_ ou uma _city_), no estado de Nevada (o mesmo de Las Vegas, da Area 51 e dos testes nucleares). _Lovely stuff._

Vamos ao _cast_ deste _show_ (retirado das páginas _About_ e _Contact_):

- Joe Sheer, CEO (`joe@megacorpone.com`)
- Tom Hudson, Web Designer (`thudson@megacorpone.com`)
- Tanya Rivera, Senior Developer (`trivera@megacorpone.com`)
- Matt Smith, Marketing Director (`msmith@megacorpone.com`)
- Alan Grofield, IT and Security Director (`agrofield@megacorpone.com`)

Também tem um email de HR (`hr@megacorpone.com`), _because of course they do_!

Tendo em conta os focos dos "atuais" projetos: _nanotech_, inovações médicas e armamento inteligente, estou surpreendido por não ver o Tom Cruise. Acho que ele iria adorar isto para um dos filmes dele.

Também tem ofertas de emprego (onde se mencionam Citrix e FirePass). Não me responderam.

### 9.

Assumindo uma relação com a pergunta anterior.

Dadas as ofertas de emprego, temos indícios de parte da sua _tech stack_: Citrix e FirePass. Não confirma o inventário atual, mas dá pistas úteis para o plano de um ataque mais técnico.

No entanto...

A informação recolhida sustenta sobretudo um cenário hipotético de engenharia social, diretamente através de _spear phishing_. Um ataque de _watering hole_ também seria concebível em teoria, mas exigiria informação adicional sobre os sites habitualmente frequentados pelos alvos, o que não foi identificado nesta recolha.

Isto porque a esmagadora maioria da informação recolhida é sobre Quem? e Onde? (assumindo o meu modelo pessoal de organização de OSINT: O quê? Quem? Onde? Como?). Temos informações sobre o pessoal, as suas _roles_, contactos e áreas profissionais, as quais podemos expandir com mais OSINT sobre os seus perfis públicos.
