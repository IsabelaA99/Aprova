# Aprova: plano de estudos para Analista de TI do Banco Central

Aplicação web para estudar para o concurso de **Analista de TI do Banco Central (banca Cebraspe)**. Ela junta o que normalmente fica espalhado em planilhas, PDFs e apps de flashcards: o que estudar primeiro, quando revisar, como está o desempenho e como treinar a prova discursiva.

**Acesse:** _link da Vercel (será preenchido após o deploy)_

![Tela Hoje: assuntos do dia, contagem regressiva para a prova e a semana planejada](docs/hoje.jpg)

## O problema

O edital do concurso tem 70 tópicos em duas provas objetivas e duas discursivas, e o próximo edital ainda não saiu. Estudar tudo com o mesmo peso não funciona. É preciso saber **o que tem mais chance de cair**, **revisar no tempo certo** para não esquecer e **treinar no formato da banca** (itens de Certo ou Errado, em que um erro anula um acerto).

## O que o Aprova faz

| Tela | O que tem |
| --- | --- |
| **Hoje** | Assuntos e blocos do dia, a fila de revisão, a contagem regressiva para a prova e a semana planejada. |
| **Radar** | Estimativa de quantos itens de cada tópico devem cair. Cruza a distribuição oficial do edital de 2024, o que caiu na prova de 2024 e um peso editorial por tópico. Ordena "onde estudar primeiro" por chance de cair × quanto você ainda erra. |
| **Cronograma** | Plano até a data da prova, com o que está concluído e o que está atrasado. |
| **Revisões e Flashcards** | 610 itens de Certo ou Errado em 70 assuntos, com repetição espaçada (1, 3, 7, 14, 30 e 60 dias). Errou ou chutou, o item volta amanhã. |
| **Discursivas** | 10 provas no formato Cebraspe, uma resposta modelo comentada linha por linha (o que foi feito, como e qual exigência da banca atende), a pontuação por aspecto e um corretor de desconto por erros. |
| **Normativos** | 12 fichas de normas cobradas no edital (LGPD, LAI, Pix, Open Finance, resoluções do CMN, entre outras). Cada artigo marcado para memorizar volta em lacuna em 1, 3, 7, 15, 30 e 45 dias. |
| **Evolução** | Desempenho por matéria, calibração (certeza × acerto) e tipos de erro. |
| **Matérias** | Todos os tópicos do edital, com links para treinar em bancos de questões. |

![Radar de probabilidade: tópicos ordenados por chance de cair](docs/radar.jpg)

![Discursiva: resposta modelo comentada linha por linha](docs/discursiva.jpg)

![Flashcards de Certo ou Errado com repetição espaçada](docs/flashcards.jpg)

## Recursos de IA (versão no claude.ai)

Quando o Aprova é aberto no claude.ai, os botões marcados com ✦ usam o Claude para:

- gerar novos itens de Certo ou Errado a partir dos tópicos do edital;
- explicar por que um item está certo ou errado;
- conduzir a **técnica de Feynman** (perguntas sobre o que foi estudado ontem, com correção da explicação);
- gerar os **simulados** de sábado;
- ler as páginas de um PDF de questões já resolvido, reconhecer pelo grifo a resposta marcada, conferir com o gabarito e transformar cada questão em item de revisão.

Na **versão pública** (Vercel), esses botões ficam escondidos e um aviso explica isso. Todo o resto funciona normalmente.

## Decisões técnicas

- **Um único arquivo `index.html`,** sem build e sem dependências de servidor. Abre em qualquer lugar, inclusive offline.
- **Os dados ficam no navegador** (`localStorage`). No claude.ai, eles também são sincronizados com o banco do artifact, e o selo no topo mostra "salvo na nuvem" ou "só neste aparelho".
- **PDF.js** (pasta `vendor/`) para ler PDFs de questões dentro do navegador.
- **Conteúdo autoral:** os flashcards, as discursivas e as fichas de normas foram escritos no estilo Cebraspe. Questões de bancos pagos não são copiadas; cada assunto tem um link para treinar no QConcursos.
- **A IA é opcional:** a aplicação detecta se o Claude está disponível e só então mostra os recursos de IA (`html.ai-on`).

## Como rodar

```bash
git clone https://github.com/IsabelaA99/Aprova.git
cd Aprova
python -m http.server 8000   # ou qualquer servidor estático
# abra http://localhost:8000
```

## Próximos passos (v2)

A próxima versão troca a IA dependente do claude.ai por um backend próprio com **RAG**:

- **Backend:** Python, FastAPI e LangChain.
- **Busca vetorial:** o edital e os materiais de estudo divididos em trechos, com embeddings, no Supabase + pgvector.
- **Respostas com fonte citada:** explicações e itens novos ancorados no trecho do material.
- **Correção de discursivas** com rubrica da banca.
- **Avaliação do RAG:** um conjunto de perguntas com gabarito, medindo recuperação e fidelidade.
