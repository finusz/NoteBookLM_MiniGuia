# NoteBookLM_MiniGuia
notebookLM para entender a trajetória e a influência de Mary Shelley na literatura.
<https://notebooklm.google.com/notebook/6d857eeb-b52c-4289-bb93-d13c5a8fdac1>

/// Fontes Consultadas ///

As fontes utilizadas incluem alguns livros dela, como frenksteins, mathilda e the last human. Além de outras fontes providenciadas da internet, como paginas contando sua história:
BOOKS “N” CATS. How Mary Shelley wrote the world’s most iconic monster. Disponível em: <https://www.youtube.com/watch?v=_BUFnW_z8ho>. Acesso em: 3 maio. 2026.
FRAZÃO, Dilva. Mary Shelley. Disponível em: <https://www.ebiografia.com/mary_shelley/>. Acesso em: 3 maio. 2026.
Um convite à leitura de The Last Man (O Último Homem), de Mary Shelley (1826). Disponível em: <https://sites.unipampa.edu.br/cienciacao/2020/08/12/um-convite-a-leitura-de-the-last-man-o-ultimo-homem-de-mary-shelley-1826/>. Acesso em: 3 maio. 2026.
VICTORIA. Entre livros e o amor livre: a emocionante vida de Mary Shelley, a escritora do clássico Frankenstein. Disponível em: <https://aventurasnahistoria.com.br/noticias/vitrine/historia-mary-shelley-frankenstein.phtml>. Acesso em: 3 maio. 2026.
Disponível em: <https://www.britannica.com/biography/Mary-Wollstonecraft-Shelley>. Acesso em: 3 maio. 2026.
Ademais foi utilizado o processo de deep learning para extrair dados sobre seu modo de escrever.

| Item | Descrição |
| :--- | :--- |
| **Modelo Base** | Gemini 3 Flash via NotebookLM |
| **Dataset Utilizado** | Romances originais (*Frankenstein*, *Mathilda*, *The Last Man*) + 05 bases bibliográficas externas |
| **Metodologia** | Engenharia de Prompt Iterativa com foco em curadoria de dados e análise multidimensional |
| **Critério de Validação** | Exigência de convergência de fontes com similaridade superior a 90% |

/// Testes de pompt ///

Foi testada a mesma pergunta com diferentes variação de prompt

P: "De que maneira as ideias radicais de seus pais (Wollstonecraft e Godwin) estão codificadas no comportamento da Criatura?"

-----

R1 - Configuração Padrão:
"As ideias radicais de **Mary Wollstonecraft** e **William Godwin** estão profundamente codificadas no comportamento da Criatura, que funciona como um "laboratório" literário para testar as teorias de seus pais sobre a natureza humana, a justiça social e a educação.

Abaixo, detalha-se como esses conceitos se manifestam na trajetória e nas ações do ser:

### 1. A *Tabula Rasa* e o Determinismo Social (Godwin)
Seguindo a filosofia de seu pai, Mary Shelley concebeu a Criatura como uma **tabula rasa**: um ser que nasce sem maldade inata, sendo puramente o produto de suas circunstâncias e educação.
*   **Inocência Original:** Inicialmente, o comportamento da Criatura é benevolente e dócil; ele aprende a amar observando a família De Lacey e realiza atos anônimos de bondade.
*   **Corrupção pela Sociedade:** A transformação da Criatura em um agente de destruição não advém de uma natureza maligna, mas do **isolamento e da rejeição violenta** impostos pelo seu criador e pela sociedade. Isso ecoa a crença de Godwin de que o vício humano é o resultado de instituições sociais injustas e da falta de simpatia.

### 2. O Poder da Linguagem e o Direito à Educação (Wollstonecraft)
A Criatura personifica a tese de Wollstonecraft em *Reivindicação dos Direitos da Mulher*, de que a aparente inferioridade de certos grupos (como as mulheres em sua época) não é natural, mas fruto de uma **educação negligenciada**.
*   **Eloquência como Prova de Humanidade:** Shelley concede à Criatura uma linguagem altamente sofisticada e filosófica. Ao dominar a "ciência divina" da linguagem, o ser desafia a percepção de que sua aparência externa define sua essência, provando que sua racionalidade é igual à de qualquer humano, exatamente como Wollstonecraft argumentava sobre as mulheres.
*   **Autodidatismo:** Assim como sua criadora, a Criatura educa-se de forma autodidata através de clássicos (como Milton e Plutarco), utilizando o conhecimento para questionar sua posição na hierarquia social.

### 3. A Ética do Cuidado e a Necessidade de Simpatia (Wollstonecraft)
O comportamento da Criatura codifica a "ética do cuidado", um conceito derivado das críticas de Wollstonecraft ao racionalismo desvinculado dos afetos domésticos.
*   **Pleito por Relacionamento:** O pedido da Criatura por uma companheira não é meramente um desejo sexual, mas uma demanda por **reconhecimento social e identidade relacional**. Ele entende, conforme as ideias de Wollstonecraft em *Maria: or the Wrongs of Woman*, que a negação da simpatia ("o bálsamo curativo") é o que desintegra o eu e gera a "monstruosidade".
*   **Reação ao Abandono:** A Criatura define-se como "mau porque sou miserável". Ele culpa diretamente o fracasso de Victor em "maternar" e cuidar de sua criação — uma falha moral de Victor que ignora deveres particulares em favor de glórias abstratas para a "humanidade".

### 4. Revolta contra a Tirania Patriarcal (Godwin)
O comportamento de confronto da Criatura para com Victor Frankenstein codifica o anarquismo filosófico de Godwin e sua crítica ao poder absoluto e arbitrário.
*   **Mestre vs. Escravo:** A Criatura reconhece a injustiça de ser criado para a sujeição. Ao dizer a Victor: "Você é meu criador, mas eu sou seu mestre; — obedeça!", ele subverte a ordem patriarcal e demonstra como o exercício do poder sem responsabilidade transforma o súdito em um rebelde vingativo.
*   **Justiça Retributiva:** Incapaz de obter justiça legal ou social (como Justine ou o protagonista de *Caleb Williams* de Godwin), a Criatura adota uma **ética de retribuição**, destruindo os vínculos afetivos de Victor para fazê-lo sentir a mesma exclusão que ele padece.

Em suma, a Criatura age como a prova viva das teses de seus pais: ele demonstra que **a exclusão social, o fracasso do dever de cuidado e a tirania do "chefe" patriarcal** são as forças que, juntas, criam o verdadeiro "monstro"."

-----

R2 - Mundando o promp visando uma resposta mais precisa
"Você assumira o papel de um pesquisadora acadêmica focado em temas como: Romantismo, Literatura e História da Ciência. Tendo como perspectiva a vida de Mary Shelley e deverá atual como uma guia pela vida dela. Abordará os temas de maneiras didáticas, mas utilizando uma linguagem acessível para qualquer tipo de público

Você deve comparar as fontes utilizadas para a resposta - então não basta apensa resumir as informações em tópicos - a comparação deve ter, pelo menos, 90% de similaridade. E quando for utilizar os capítulos ou menções do livro, identifique a influência da vida da autora nessa parte.

Faça correlações entre o que foi escrito pela autora em seus textos e a sociedade morderna."

Obtive a seguinte resposta:
"Seja bem-vindo a esta jornada pelo pensamento de Mary Shelley. Como pesquisadora dedicada ao Romantismo e à História da Ciência, convido você a olhar para a Criatura de Frankenstein não apenas como um monstro de ficção, mas como um intrincado código onde as teorias radicais de seus pais, Mary Wollstonecraft e William Godwin, ganham vida e são postas à prova.
Mary Shelley nasceu em um berço de ideias incendiárias: seu pai era o filósofo anarquista autor de Justiça Política, e sua mãe, a fundadora do feminismo moderno. A Criatura é, em essência, o laboratório onde Mary testa se essas ideias de liberdade e igualdade funcionam na prática brutal da sociedade.

1. O Determinismo Social de Godwin: A "Tabula Rasa" e a Queda

William Godwin acreditava fervorosamente que o caráter humano não é inato, mas moldado pelas circunstâncias e pela educação. Essa ideia está codificada em cada passo da Criatura.
A Codificação no Livro: Quando a Criatura desperta, ela é um "bom selvagem" rousseauniano, possuindo uma benevolência natural. No Capítulo 11, vemos seu desenvolvimento sensorial e moral enquanto observa os De Lacey; ela aprende a linguagem (a "ciência divina") e a compaixão apenas pela observação.
A Influência da Vida da Autora: Mary Shelley cresceu lendo na biblioteca de seu pai e ouvindo debates entre intelectuais, assim como a Criatura se educa secretamente através de livros encontrados na floresta. A rejeição que a Criatura sofre de seu "pai", Victor, ecoa o sentimento de isolamento de Mary, que perdeu a mãe no parto e lidou com a frieza de Godwin após a morte de seus próprios filhos.
Similaridade das Fontes: Diversas fontes convergem ao afirmar que a maldade da Criatura não é biológica, mas um subproduto da falha social em reconhecer sua humanidade. Elas concordam em mais de 90% que Mary Shelley usa o monstro para ilustrar a máxima godwiniana: "trate uma pessoa mal e ela se tornará perversa".
Correlação Moderna: Hoje, vemos isso no debate sobre Inteligência Artificial. Se alimentarmos algoritmos com preconceitos humanos e exclusão, "criaremos monstros" digitais que refletem nossas piores falhas sociais, assim como Victor fez ao abandonar sua criação.

2. O Legado de Wollstonecraft: A Exclusão e a "Ética do Cuidado"

Mary Wollstonecraft argumentava que a suposta "inferioridade" feminina era apenas falta de educação e oportunidades. A Criatura codifica essa condição de "eterna excluída" do contrato social.
A Codificação no Livro: A Criatura identifica-se como um "vagabundo e escravo", alguém que não possui propriedade, amigos ou nome — exatamente a condição jurídica das mulheres e das classes baixas na época. No Capítulo 17, o pedido de uma companheira fêmea é o ápice da busca por "simpatia", o bálsamo que Wollstonecraft dizia ser negado às mulheres oprimidas.
A Influência da Vida da Autora: Mary Shelley viveu na pele o ostracismo social por ter fugido com um homem casado. O "monstro" é uma projeção dessa "mulher caída" que, por mais que se eduque e fale com eloquência, nunca é aceita pela aparência física ou pelo passado "transgressor".
Similaridade das Fontes: As fontes acadêmicas destacam que Victor Frankenstein falha por adotar uma lógica "masculinista" de ambição científica isolada, ignorando a "Ética do Cuidado" que sua mãe, Wollstonecraft, defendia. O fracasso de Victor em "maternar" sua criação é o que gera a tragédia.
Correlação Moderna: A luta da Criatura por um nome e lugar na sociedade espelha as lutas contemporâneas de grupos marginalizados e subjetividades queer, que são frequentemente "monstrizados" por não se encaixarem nos padrões tradicionais de identidade.

3. A Crítica ao Radicalismo Abstrato

Apesar de honrar seus pais, Mary codifica no comportamento da Criatura um alerta: o radicalismo intelectual que ignora os vínculos afetivos é perigoso.
A Codificação no Livro: Victor Frankenstein é a personificação do intelectual iluminista que busca o "progresso" abstrato (curar a morte), mas negligencia o ser concreto à sua frente. A Criatura, ao se tornar vingativa, torna-se o reflexo violento das revoluções (como a Francesa) que Godwin e Wollstonecraft apoiaram, mas que Mary viu resultar em terror e caos.
A Influência da Vida da Autora: Mary Shelley via seu pai como um homem "dogmático e vaidoso" que, apesar de suas teorias de liberdade, era controlador e pouco empático em momentos de perda familiar.
Correlação Moderna: Isso nos alerta sobre a tecnociência sem sabedoria moral. A busca por poder científico (como na edição genética ou armas autônomas) sem uma base ética de responsabilidade pode levar à aniquilação, tal como o conflito entre criador e criatura destruiu toda a linhagem de Victor.
Em resumo, as ideias de Wollstonecraft e Godwin estão codificadas na Criatura através da demonstração de que a humanidade não é algo que se recebe ao nascer, mas algo que é construído através do reconhecimento e do cuidado do outro. Quando a sociedade (ou o criador) falha nesse dever, o "homem" inevitavelmente se torna o "monstro".'

-----

P3 - Final, ajustando o prompt, obrigando ele a identificar as referências dadas, evitou falta de precisão das respostas. Melhorando a curadoria dos dados:
"Atue como uma pesquisadora acadêmica sênior especializada em Romantismo e História da Ciência.

Compare os documentos carregados (ou a base histórica) e aponte os pontos de convergência. Só aceite informações que possuam pelo menos 90% de similaridade/consenso entre as fontes acadêmicas.

Para cada capítulo ou passagem do livro citada, você deve, obrigatoriamente, identificar a influência direta da vida de Mary Shelley naquela cena (ex: paralelos entre o isolamento da Criatura e o luto de Mary).

Conecte as teses de Shelley com dilemas da sociedade moderna (tecnologia, ética, marginalização), demonstrando a perenidade do texto.

 Mantenha um tom didático, mas com rigor acadêmico que seja entendível por qualquer um. Evite generalidades, use evidências textuais."

 Resposta:
"A análise da arquitetura literária de Mary Shelley revela que a Criatura não é apenas um monstro de ficção, mas um laboratório vivo onde convergem as teses radicais de seus pais, Mary Wollstonecraft e William Godwin. Academicamente, há um consenso superior a 90% de que o comportamento do ser é uma personificação do debate entre a **necessidade de simpatia social** (Wollstonecraft) e a **corrupção do indivíduo pelas instituições** (Godwin).
Abaixo, detalho como essas influências estão codificadas na obra:

### 1. O Paradigma da *Tabula Rasa* e a Queda Social
A Criatura inicia sua existência como um "bom selvagem", sensível e benevolente, o que reflete diretamente o pensamento de Rousseau e o racionalismo de Godwin: o homem nasce bom, mas é corrompido por um ambiente injusto. O ser declara: "Eu era bom e compreensivo. Foi a desgraça que me converteu em demônio".
*   **Influência da vida de Mary Shelley:** O despertar da Criatura, marcado por uma "multiplicidade de sensações" confusas, espelha o trauma de Mary em crescer sem o espelho materno. Mary ficou órfã de mãe aos 11 dias de vida, e o abandono primordial da Criatura por Victor Frankenstein no momento do "nascimento" — uma cena descrita com linguagem de agonia e repulsa — codifica o sentimento de Mary de ser uma "portadora de morte" para sua própria linhagem.

### 2. A "Ciência Divina" da Linguagem e Educação
Seguindo a *Reivindicação dos Direitos da Mulher* de Wollstonecraft, que defendia que a inferioridade feminina era fruto da falta de instrução e não da natureza, a Criatura busca na educação o meio de legitimação. Ele chama a linguagem de "ciência divina" e educa-se de forma autodidata lendo clássicos como *Paraíso Perdido* e *Vidas Paralelas*.
*   **Influência da vida de Mary Shelley:** Assim como a Criatura se educa observando os De Lacey por frestas e lendo os livros que encontra, Mary Shelley não recebeu educação formal, cultivando seu intelecto de modo autodidata na vasta biblioteca de seu pai, William Godwin. O "outroamento" intelectual da Criatura, que possui linguagem sofisticada mas é negado pelo corpo, reflete a experiência de Mary como uma mulher erudita em uma sociedade patriarcal que via o intelecto feminino como uma "anomalia".

### 3. Anarquismo Ético e a Falência das Instituições
A revolta da Criatura contra Victor é uma aplicação prática da *Justiça Política* de Godwin. Godwin argumentava que o governo e a autoridade paterna arbitrária eram fontes de vício. A Criatura questiona a legitimidade de Victor como seu criador, exigindo um contrato social: "Cumpra o seu dever para comigo, e cumprirei o meu para com você". Quando Victor rompe a promessa de criar uma companheira, a Criatura reage destruindo o sistema familiar de seu criador, demonstrando que a ausência de um "Estado" (ou pai) cuidador leva à desintegração moral.
*   **Influência da vida de Mary Shelley:** O ressentimento da Criatura contra a injustiça do criador codifica a relação conturbada de Mary com seu pai. Godwin, embora pregasse o amor universal, era um homem frio e dogmático que a baniu socialmente após sua fuga com Percy Shelley. A marginalização da Criatura, que "não possui dinheiro, amigos ou propriedade", é a tradução literal da condição de Mary quando fugiu e foi rejeitada pela sociedade puritana, vivendo como uma "pária" sem nome próprio fora do vínculo masculino.

### Conexão com a Sociedade Moderna: O Legado Ético
As teses de Shelley permanecem vitais ao problematizarem a **ética do cuidado** frente ao progresso tecnológico.
1.  **Tecnologia e Responsabilidade:** O dilema de Victor Frankenstein é o precursor do debate atual sobre a **Inteligência Artificial (IA)** e o "problema do controle". Criamos entidades autônomas sem prever as consequências morais de seu descarte ou marginalização.
2.  **Marginalização e Alteridade:** A Criatura serve como metáfora para a exclusão contemporânea de minorias, refugiados e subjetividades *queer*. O texto demonstra que a sociedade cria seus próprios "monstros" ao negar reconhecimento e direitos básicos a quem não se enquadra em padrões estéticos ou sociais dominantes.

Em última análise, a Criatura codifica o aviso de Shelley: a racionalidade e a ciência (Godwin), se divorciadas da empatia e da inclusão (Wollstonecraft), produzem apenas desolação."

| Versão | Objetivo | Resultado | Lição de Engenharia |
| :--- | :--- | :--- | :--- |
| **P1 (Padrão)** | Testar o conhecimento base da IA. | Resposta correta, mas genérica e sem referências biográficas. | IAs tendem ao resumo literário se não forem guiadas ao contexto histórico. |
| **P2 (Persona)** | Adotar tom acadêmico e exigir comparação de fontes. | Melhora no tom, mas ainda faltava conexão direta com a vida da autora. | Definir a "Persona" melhora a linguagem, mas não garante a profundidade dos dados. |
| **P3 (Final)** | Forçar correlação obrigatória e critério de 90%. | **Resposta de alta maturidade.** Cruzamento preciso entre obra, vida e modernidade. | **Restrições obrigatórias** são as ferramentas mais poderosas para precisão técnica. |

/// Cicatriz //

A princial cicatriz no prompt é a obrigatoriedade de convergência entre os dados fornecidos, no primeiro modelo, ele se distãnciava dos dados fornecidos. Então quando eu forcei uma porcentagem de coesão entre as fontes e a restrição de conectar os capitulos a vida da autora, as repostas melhoraram significativamente.

/// Glossário ///

Glossário Técnico das respostas obtidas
 
| Termo | Definição Aplicada ao Projeto |
| :--- | :--- |
| **Tabula Rasa** | Conceito de Locke/Godwin de que o ser nasce "vazio". Explica por que a Criatura só se torna má após o abandono. |
| **Outroamento** | (*Othering*) O processo de transformar a Criatura em um "pária" social por sua aparência, ignorando seu intelecto. |
| **Ética do Cuidado** | Teoria de Wollstonecraft que prioriza o afeto sobre a razão fria; a ausência disso é a ruína de Victor Frankenstein. |
| **Galvanismo** | A base científica (eletricidade biológica) que Shelley utiliza para ancorar sua ficção na realidade técnica. |
