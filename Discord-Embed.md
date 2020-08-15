# DiscordMetadata
Classe principal que possui a URL, validação, mensagem e função de envio da mensagem.

* Construtor
  * DiscordEmbed()
  * DiscordEmbed([string]$title)
  * DiscordEmbed([string]$title, [string]$description)
  * DiscordEmbed([string]$title, [string]$description, [string]$url)
  * DiscordEmbed([string]$title, [string]$description, [Colors]$color) 
  * DiscordEmbed([string]$title, [string]$description, [string]$url, [string]$color)
* Propriedades
  * title
  * description
  * url
  * author
  * image
  * thumbnail
  * footer
  * timestamp
  * fields
* Metodos
  * [DiscordEmbed]SetTitle([string]$title)
  * [DiscordEmbed]SetDescription([string]$description)
  * [DiscordEmbed]SetColorName([string]$color)
  * [DiscordEmbed]SetUrl([string]$url)
  * [DiscordEmbed]SetTimestamp([datetime]$timestamp)
  * [DiscordEmbed]SetTimestampNow()
  * [DiscordEmbedAutor]GoAutor()
  * [DiscordEmbed]SetAutor([string]$name)
  * [DiscordEmbed]SetAutor([string]$name, [string]$url)
  * [DiscordEmbed]SetAutor([string]$name, [string]$url, [string]$icon_url) 
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()
  * [DiscordEmbedField]GoNewField()

