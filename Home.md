## Bienvenue dans la documentation de `pdf-autofiller`!

PDF-Autofiller sera un programme servant à automatiser le processus de demandes de remboursements pour tout ce qui a rapport au Club CEDILLE.
Le programme sera écrit en Golang, lira une configuration écrite en `YAML` contenant toutes les informations importantes afin de remplir le PDF (à déterminer), et ensuite le programme créera un PDF avec ces informations pour finalement l'envoyer à la régie des clubs par courriel. Le programme sera donc un CLI utilisant [la librairie Cobra](https://github.com/spf13/cobra).