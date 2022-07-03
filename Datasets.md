## Trade Register Website

The [Registerbekanntmachung website](https://www.handelsregisterbekanntmachungen.de/index.php?aktion=suche) contains announcements concerning entries made into the companies, cooperatives, and partnerships registers within the electronic information and communication system. You can search for the announcements. Each announcement can be requested through the link below. You only need to pass the query parameters rb_id and land_abk. For instance, we chose the state Rheinland-Pfalz rp with an announcement id of 56267, the new entry of the company BioNTech.

```shell
export STATE="rp" 
export RB_ID="56267"
curl -X GET  "https://www.handelsregisterbekanntmachungen.de/skripte/hrb.php?rb_id=$RB_ID&land_abk=$STATE"
```

## Lobby Register website

The [Lobbyregister website](https://www.lobbyregister.bundestag.de/startseite) contains entries that reflect structures of influence exerted by interest representatives on the political decision-making process. It is intended to help strengthen public trust in politics and the legitimacy of the decision-making processes of parliament and government.

This data is also provided for machine processing. For a single interest the register number and ID are needed. These can then be placed in a corresponding link, on which a GET request is then sent. Here as an example the request to the data of SAP SE:

```shell
export REGISTER_ID="R002180"
export ID="8088"
curl -X GET "https://www.lobbyregister.bundestag.de/sucheJson/${REGISTER_ID}/${ID}"
```