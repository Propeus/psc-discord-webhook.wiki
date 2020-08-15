# DiscordMessage
Classe principal que possui a URL, validação, mensagem e função de envio da mensagem.

* Construtor
  * DiscordMessage([string]$content, [string]$username, [string]$avatar_url)
  * DiscordMessage([string]$content, [string]$username)
  * DiscordMessage([string]$content)
* Propriedades
  * username
  * avatar_url
  * content
  * embeds
* Metodos
  * [DiscordMessage]SetUsername([string]$username)
  * [DiscordMessage]SetAvatarUrl([string]$avatar_url)
  * [DiscordMessage]SetContent([string]$content)
  * [DiscordEmbed]GoNewEmbed()
  * [DiscordEmbed]AddEmbed([string]$title)
  * [DiscordEmbed]AddEmbed([string]$title, [string]$description)
  * [DiscordEmbed]AddEmbed([string]$title, [string]$description, [string]$url)
  * [DiscordEmbed]AddEmbed([string]$title, [string]$description, [Colors]$color)
  * [DiscordEmbed]AddEmbed([string]$title, [string]$description, [string]$url, [string]$color)
  * [string]Generate()

## Propriedades
### username
* Descrição: Nickname do bot
* Tipo: string
* Obrigatório: Sim
* Valor padrão: N/A

### avatar_url
* Descrição: Define um icone para o bot
* Tipo: string
* Obrigatório: Não
* Valor padrão: N/A

### content
* Descrição: Mensagem a ser enviado. Um content pode substituir um embed
* Tipo: string
* Obrigatório: Depende se o embed existe
* Valor padrão: N/A

### embeds
* Descrição: Lista de embeds a ser enviado para o discord. Um embed pode substituir um content
* Tipo: System.Collections.Generic.List[DiscordEmbed]
* Obrigatório: Depende se o content existe
* Valor padrão: N/A

## Metodos

### SetUsername
* Descrição: Define um nome para o bot
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * username
    * Descrição: Nome a ser trocado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### SetAvatarUrl
* Descrição: Define um icone para o bot
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * avatar_url
    * Descrição: url a ser trocado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### SetContent
* Descrição: Define uma mensagem para o bot
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * content
    * Descrição: mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### GoNewEmbed
* Descrição: Cria um novo embed
* Retorno: DiscordEmbed
* Estático: Não
* Parametros: N/A

### AddEmbed
* Descrição: Cria um novo embed com o titulo
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * title
    * Descrição: titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### AddEmbed
* Descrição: Cria um novo embed com o titulo e descrição
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * title
    * Descrição: titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * description
    * Descrição: descrição da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### AddEmbed
* Descrição: Cria um novo embed com o titulo com link e descrição
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * title
    * Descrição: titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * description
    * Descrição: descrição da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * url
    * Descrição: url do titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### AddEmbed
* Descrição: Cria um novo embed com o titulo com link e descrição e adiciona uma cor no embed
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * title
    * Descrição: titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * description
    * Descrição: descrição da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * url
    * Descrição: url do titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * color
    * Descrição: cor da embed a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### AddEmbed
* Descrição: Cria um novo embed com o titulo com descrição e adiciona uma cor no embed
* Retorno: DiscordMessage
* Estático: Não
* Parametros:
  * title
    * Descrição: titulo da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * description
    * Descrição: descrição da mensagem a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A
  * color
    * Descrição: cor da embed a ser enviado
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### Generate
* Descrição: Transforma a mensagem em JSON
* Retorno: string
* Estático: Não
* Parametros: N/A