# Global

*Schema fonctionnel*
![](https://cdn.discordapp.com/attachments/908308607337123841/971879007333281882/schema-fonctionnel.png)

# Serveur
## Websocket

*Schema de l'algorithme*
![](https://cdn.discordapp.com/attachments/908308607337123841/971879593764081684/Algorithm-schema.png)

### Types

Il y a plusieurs types de data envoyées par le client et le serveur.

| **Type** | **Exemple** | **Explication** |
|:---------|:--------------|:----------------|
| Move | ![](https://cdn.discordapp.com/attachments/908308607337123841/971883496161300530/unknown.png) | Envoyé à tous les clients (sauf le client émetteur) lorsqu'un client est en mouvement, permet donc la synchronisation des positions des joueurs en temps réel |
| Anim | ![](https://cdn.discordapp.com/attachments/908308607337123841/971885551559000144/unknown.png) | Envoyé à tous les clients (sauf le client émetteur) lorsqu'un client change d'animation, permet donc la synchronisation des animations des joueurs en temps réel |
| ModelChoice | ![](https://cdn.discordapp.com/attachments/908308607337123841/971885970800640031/unknown.png) | Envoyé à tous les clients (sauf le client émetteur) lorsqu'un client change d'avatar, permet donc la synchronisation des avatars des joueurs en temps réel |
| AddPlayer / RemovePlayer | ![](https://cdn.discordapp.com/attachments/908308607337123841/971886592765591614/unknown.png) | Envoyé à tous les clients (sauf le client émetteur) lorsqu'un client se connecte, permet donc la synchronisation des joueurs en temps réel |
| Chat | ![](https://cdn.discordapp.com/attachments/908308607337123841/971887490061451364/unknown.png) | Envoyé à tous les clients lorsqu'un client écrit dans le chat |
