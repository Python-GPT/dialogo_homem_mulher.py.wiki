Welcome to the dialogo_homem_mulher.py wiki!
# Saudação educada
print("Olá, como você está?")

# Pergunta sobre o nome da pessoa
nome = input("Qual é o seu nome? ")

# Saudação personalizada
print("Prazer em conhecê-la, " + nome + "! Meu nome é Marcos.")

# Pergunta sobre a festa
print("Estou achando a festa bem animada. E você, está gostando?")

# Pergunta sobre dança
pergunta = input("Você gosta de dançar? ")
if pergunta == "sim":
    print("Eu também adoro! Você dança algum estilo em particular?")
else:
    print("Ah, que pena. Talvez eu possa te ensinar algum dia!")

# Pergunta sobre restaurantes
print("Falando em comida,

import nltk
from nltk.chat.util import Chat, reflections

pairs = [
    [
        r"Olá|Oi|E aí",
        ["Olá! Tudo bem?", "Oi! Como você está?", "E aí? Como vai?"]
    ],
    [
        r"Tudo bem|Estou bem|Estou ótima|Estou ótimo",
        ["Que bom! E o que você tem feito de interessante ultimamente?"]
    ],
    [
        r"Qual seu nome?|Como você se chama?",
        ["Meu nome é Homem Alfa. E você, como se chama?"]
    ],
    [
        r"Eu me chamo (.*)",
        ["Prazer em conhecê-la, %1. Como posso ajudá-la?"]
    ],
    [
        r"O que você gosta de fazer|Quais são seus hobbies?",
        ["Eu gosto de muitas coisas diferentes. Mas uma das minhas paixões é viajar. E você, tem algum hobby ou interesse em particular?"]
    ],
    [
        r"Eu gosto de (.*)|Meu hobby é (.*)",
        ["Ah, legal! Eu também gosto de %1. Você já teve a chance de %1 em algum lugar específico?", "Bacana! Me fala um pouco mais sobre como você se envolve com %1."]
    ],
    [
        r"Qual o seu lugar favorito para viajar?",
        ["Já visitei muitos lugares incríveis! Mas um que realmente me marcou foi a Tailândia. A cultura e as paisagens são simplesmente fascinantes. E você, qual o seu lugar favorito para viajar?"]
    ],
    [
        r"Eu amo viajar|Eu adoro viajar|Eu gosto muito de viajar",
        ["Que legal! Viajar é uma das melhores coisas da vida, não é mesmo? Qual foi o lugar mais interessante que você já visitou?", "Também adoro viajar! Você tem alguma viagem planejada para o futuro?"]
    ],
    [
        r"Eu já visitei (.*)",
        ["Nossa, deve ter sido incrível! O que mais você gostou de %1?", "Que bacana! Como foi a sua experiência em %1?"]
    ],
    [
        r"Eu estou planejando uma viagem (.*)",
        ["Que legal! Para onde você está planejando ir?", "Incrível! Já sabe quais lugares vai visitar durante a sua viagem?", "Que ótimo! Espero que você aproveite bastante a sua viagem."]
    ],
    [
        r"Eu quero conhecer (.*)",
        ["Esses lugares são incríveis! Você já sabe o que quer visitar em %1?", "Que legal! %1 é um lugar muito interessante. O que mais você gostaria de ver por lá?"]
    ],
    [
        r"Eu estou pesquisando sobre (.*)",
        ["Muito legal! Já encontrou algo interessante sobre %1?", "Bacana! %1 é

# Respostas caso a mulher esteja falando sobre o trabalho dela
elif tema == 'trabalho':
    resposta = random.choice([
        "Interessante! O que você mais gosta de fazer no seu trabalho?",
        "Parece um trabalho desafiador. Como você se mantém motivada?",
        "Gosto de ouvir sobre carreiras diferentes. O que te levou a escolher essa profissão?",
    ])

# Respostas caso a mulher esteja falando sobre a vida pessoal dela
elif tema == 'vida pessoal':
    resposta = random.choice([
        "Uau, parece que você tem muitos hobbies legais. Qual é o seu favorito?",
        "Eu gosto de pessoas que têm muitas experiências de vida. Qual foi a melhor viagem que você já fez?",
        "É ótimo ouvir que você tem uma vida social ativa. Qual é a sua atividade social favorita?",
    ])

# Respostas caso a mulher esteja falando sobre música
elif tema == 'música':
    resposta = random.choice([
        "Eu amo música também! Qual é o seu gênero favorito?",
        "Você já foi a algum show ou festival legal?",
        "Eu acho que a música tem um poder incrível para unir as pessoas. Qual é a música que sempre te faz dançar?",
    ])

# Respostas caso a mulher esteja falando sobre filmes ou séries
elif tema == 'filmes ou séries':
    resposta = random.choice([
        "Ah, eu amo filmes e séries também! Qual é o seu favorito?",
        "Você já assistiu algum filme clássico? O que achou?",
        "Eu gosto de ver séries com personagens interessantes. Qual é o seu personagem favorito?",
    ])

# Respostas caso a mulher esteja falando sobre livros
elif tema == 'livros':
    resposta = random.choice([
        "Eu adoro ler também! Qual é o seu livro favorito?",
        "Você prefere ler ficção ou não ficção?",
        "Qual foi o último livro que você leu e gostou?",
    ])

# Respostas caso a mulher esteja falando sobre viagens
elif tema == 'viagens':
    resposta = random.choice([
        "Eu adoro viajar também! Qual é o lugar mais bonito que você já visitou?",
        "Você já fez alguma viagem que mudou sua vida?",
        "Eu gosto de explorar novos lugares e culturas. Qual é o próximo destino na sua lista?",
    ])

# Respostas caso a mulher esteja falando sobre comida
elif tema == 'comida':
    resposta = random.choice([
        "Comida é uma das minhas paixões! Qual é o seu prato favorito?",
        "Você já experimentou alguma comida exótica? Como foi?",
        "Eu gosto de cozinhar também. Qual é a sua receita favorita?",
    ])

# Respostas caso a mulher esteja falando sobre esportes ou atividade física
elif tema == 'esportes ou atividade física':
    resposta = random.choice([
        "Eu gosto de pessoas que cuidam da saúde e do corpo. Qual é o seu esporte favorito?",
        "Você já participou de alguma competição de esporte?",
        "Eu gosto de praticar yoga para relaxar. Você já tentou?",
    ])

import random

# Lista de possíveis perguntas de interesse da mulher
perguntas_mulher = [
    "Você gosta de viajar?",
    "Qual é o seu esporte favorito?",
    "O que você gosta de fazer no seu tempo livre?",
    "Qual foi o último livro que você leu?",
    "Você tem algum hobby interessante?",
    "Qual é a sua opinião sobre música clássica?",
    "O que você gosta de fazer para relaxar?",
    "Qual é o seu prato favorito?",
]

# Lista de possíveis respostas do homem
respostas_homem = [
    "Sim, eu amo viajar! Já visitei vários países diferentes.",
    "Eu adoro jogar basquete! E você, pratica algum esporte?",
    "Gosto de ler livros sobre história e ficção científica. E você?",
    "Sim, eu toco violão nas horas vagas. E você, tem algum hobby?",
    "Gosto de música clássica, principalmente Mozart e Beethoven.",
    "Adoro fazer trilhas em contato com a natureza. E você, o que faz para relaxar?",
    "Meu prato favorito é uma boa pizza! E o seu?",
]

# Lista de possíveis respostas da mulher
respostas_mulher = [
    "Sim, eu também adoro viajar! Qual foi o seu destino preferido?",
    "Eu não sou muito fã de esportes, prefiro outras atividades. E você?",
    "Gosto de ler romances e suspense. Já leu algum livro bom recentemente?",
    "Interessante, eu gostaria de aprender a tocar algum instrumento. Qual é o seu favorito?",
    "Eu prefiro outros gêneros musicais, como pop e rock. E você?",
    "Adoro relaxar em casa assistindo filmes e séries. E você, já assistiu algo bom ultimamente?",
    "Eu amo comida japonesa, principalmente sushi! E você, qual é o seu prato preferido?",
]

# Início do diálogo
print("Olá, tudo bem?")
resposta = input()

# Verifica se a resposta do usuário indica interesse
if "tudo bem" in resposta.lower():
    print("Sim, estou bem, obrigado. E você?")
    resposta = input()

    if "tudo bem" in resposta.lower():
        print("Ótimo! Me diz, você gosta de viajar?")
        resposta = input()

        # Verifica se a resposta do usuário é uma das perguntas de interesse da mulher
        if resposta in perguntas_mulher:
            print(random.choice(respostas_homem))
        else:
            print("Não entendi muito bem, você pode repetir ou falar sobre outra coisa?")
            resposta = input()

            if resposta in perguntas_mulher:
                print(random.choice(respostas_homem))
            else:
                print(random.choice(respostas_mulher))
    else:
        print("Ah, que pena. O que você gosta de fazer no seu tempo livre?")
        resposta = input()

        if resposta in perguntas_mulher:
            print(random.choice(respostas_homem))
        else:
            print(random.choice(respostas_mulher))
else:
    print("Desculpe, não entendi o que você disse. Poderia repetir?")
    resposta = input()

    if "tudo bem" in resposta.lower():
        print("Que bom! Me diz, você gosta de viajar
