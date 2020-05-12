# Crontab

crontab - Tables permettant de gérer le démon cron   

```
crontab -e
```

Un fichier **crontab** contient des instructions pour le démon **cron*. Ces instructions ont la forme générale suivante : **« lancer cette commande à telle heure, tel jour »**, `# m h  dom mon dow   command `

- **m** est pour minutes [0-59];
- **h** est pour heure [0-23];
- **dom** est pour journée du mois [1-31];
- **mon** est pour mois, de janvier à décembre [1-12];
- **dow** est pour journée du dimanche au samedi [0-6];
- **command** est le chemin d'accès absolu de votre scrip

## Exemples de règles cron

1. Exécuter un script à tous les jours à minuit
```
# m h  dom mon dow   command
0 0 * * * /home/itx/scripts/script_a_executer.sh
```

2. Exécuter un script le lundi à 15h00

```
# m h  dom mon dow   command
0 15 * * 1 /home/itx/scripts/script_a_executer.sh
```

3. Exécuter un script à toutes les heures

```
# m h  dom mon dow   command
0 */1 * * * /home/itx/scripts/script_a_executer.sh
```

4. Exécuter un script à toutes les 15 minutes

```
# m h  dom mon dow   command
*/15 * * * * /home/itx/scripts/script_a_executer.sh
```

**Remarque** : Tout d'abord, vous devez avoir un script à exécuter ! Assurez-vous que ce script est exécutable en ajustant ses permissions de cette façon :
```
$ chmod +x script_a_executer.sh
```

## Exemple de Script.sh

```bash
#!/bin/bash
vm='vm-damien'
zone='europe-west1-b'
project='deel-irt'

#MOUNT COMMAND IF NEEDED
#mount_cmd="sudo mount -o ro,noload /dev/sdb /home/sylvain.picard/glow/DATA"

#CHANGE CMD WITH YOURS
cmd='echo "LAUNCHING CMD" && export PATH="/home/damien_grasset/anaconda3/bin:$PATH" && source activate rl 
&& python /home/damien_grasset/rl-irt/rl-teacher-atari/rl_teacher/teach.py -e Breakout-v0 -n synth-test-break -p 
synth -l 3000 --agent ppo_atari --num_timesteps 30000000 -i 1000 -w 12 > /home/damien_grasset/expe.log'

status=$(gcloud compute instances list --project="$project" --filter "$vm" | grep 'TERMINATED')
 
if [[ "$status" != "" ]]; then
  echo "$status"
  echo "STARTING VM"
  gcloud compute instances start "$vm" --project="$project" #--zone="$zone" 
  sleep 60

#  echo "MOUNTING SSD"
#  gcloud compute ssh "$vm" --zone="$zone" -- "$mount_cmd"
#  sleep 30

  echo "CONNECTING SSH AND LAUNCHING CMD"
  gcloud compute ssh "damien_grasset@$vm" --project="$project" --command='echo "LAUNCHING CMD" && ... &&'

fi
```