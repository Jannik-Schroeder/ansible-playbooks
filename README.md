# ansible-playbooks

## DNS-Veröffentlichung

`dns/publish.yml` läuft auf dem Automationshost. Das Inventory gibt die freigegebenen Zonen in `dns_zone_names`, das Verzeichnis der geprüften Revision in `dns_zone_directory`, den Modus `deploy` oder `refresh` in `dns_operation` und den Transport als Argumentliste in `dns_transport` vor. Der Empfänger erhält den Modus und Zonennamen als ein Argument und den exakten Dateiinhalt auf stdin. Er bestätigt die Veröffentlichung und Replikation oder liefert einen Fehler. Der erste fehlgeschlagene Transfer stoppt die Veröffentlichung.

Mit `ansible-playbook -i INVENTORY dns/publish.yml --check` werden alle Zonendateien lokal geprüft. Hostadressen und Zugangsdaten liegen im jeweiligen Betriebssystem.
