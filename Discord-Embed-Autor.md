# DiscordEmbedAutor
Classe que define um autor para a embed

* Construtor
  * DiscordEmbedAutor([string]$name)
  * DiscordEmbedAutor([string]$name, [string]$url)
  * DiscordEmbedAutor([string]$name, [string]$url, [string]$icon_url)
* Propriedades
  * name
  * url
  * icon_url
* Metodos
  * [DiscordEmbedAutor]SetName([string]$name) 
  * [DiscordEmbedAutor]SetUrl([string]$url) 
  * [DiscordEmbedAutor]SetIconUrl([string]$icon_url) 

## Propriedades
### name
* Descrição: Nome do autor da embed
* Tipo: string
* Obrigatório: Sim
* Valor padrão: N/A

### url
* Descrição: Link do autor da embed
* Tipo: string
* Obrigatório: Não
* Valor padrão: N/A

### icon_url
* Descrição: Define um icone para o autor da embed
* Tipo: string
* Obrigatório: Não
* Valor padrão: N/A

## Metodos

### SetUsername
* Descrição: Define um nome para o autor do embed
* Retorno: DiscordEmbedAutor
* Estático: Não
* Parametros:
  * name
    * Descrição: Nome do autor a ser definido
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### SetUrl
* Descrição: Define uma url para o autor do embed
* Retorno: DiscordEmbedAutor
* Estático: Não
* Parametros:
  * url
    * Descrição: URL do autor a ser definido
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A

### SetIconUrl
* Descrição: Define um ícone para o autor do embed
* Retorno: DiscordEmbedAutor
* Estático: Não
* Parametros:
  * url
    * Descrição: URL do ícone a ser definido
    * Tipo: string
    * Obrigatório: Sim
    * Valor padrão: N/A