# AWS Security Control Plane Scripts

**Youtube Link:** https://www.youtube.com/watch?v=7Pmv3BybkF0&t=16s

<p align="center">
  <b>Español</b> •
  <a href="README.md">Português / English</a>
</p>

<p align="center">
  <img src="docs/topologia.svg" alt="Topología del AWS Security Control Plane" width="900">
</p>

---

## 🌎 Español

Quien trabaja con seguridad en AWS ya lo vio pasar: cada problema recibe un script, cada script se ejecuta de una forma distinta, cada uno guarda su salida en un lugar diferente y, unos meses después, nadie sabe qué hace cada script ni si se puede confiar en él.

Este repositorio es el punto de partida para resolver eso. Antes de escanear o corregir cualquier cosa, acordamos **una sola forma de trabajar**: el mismo contrato de ejecución, las mismas salidas y la misma estructura de carpetas para todos los módulos de la serie.

> Este repositorio es un **template de GitHub**. Cada episodio de la serie **AWS Security Control Plane** es un repositorio propio, creado a partir de aquí.
>
> Esta guía en español cubre las **instrucciones de uso**. La explicación completa está en el [README principal](README.md) (portugués e inglés).

### El contrato: scan, plan y remediate

Todo módulo de la serie funciona en tres etapas, cada una con una sola responsabilidad:

1. **Scan, que solo mira.** Lee el entorno y registra lo que encontró, con evidencias. Nunca cambia nada.
2. **Plan, que solo decide.** Convierte lo que encontró el scan en un plan de acción: qué se corrige, qué queda para que lo revise una persona y qué es una excepción. Es tu vista previa del impacto.
3. **Remediate, que actúa con cuidado.** Aplica el plan. Por defecto se ejecuta en *dry-run* y solo muestra lo que haría. En modo apply corrige y registra lo planeado y lo aplicado.

> **La regla de oro:** nada se corrige por accidente. Toda ejecución puede (y debe) probarse antes en dry-run.

### El laboratorio y el script 99

Para probar un control de seguridad necesitas algo mal configurado para que lo encuentre. Por eso todo módulo trae un script `scripts/99_*`, que monta un laboratorio con problemas a propósito (los recursos están en `lab_insecure/`). Con el mismo script, usando `--destroy`, deshaces todo al final.

El ciclo completo de prueba es:

1. **Monta el escenario inseguro** con el script 99.
2. **Verifica que el scan encuentre** el problema y lo registre bien.
3. **Revisa el plan**, para confirmar que la corrección propuesta es la que esperas, sin tocar nada.
4. **Corrige**: primero en dry-run, después en apply, y ejecuta el scan de nuevo para confirmar.

### El orquestador: test-control-plane.sh

El `test-control-plane.sh` ejecuta ese ciclo por ti, en cualquier módulo de la serie. Busca las etapas `scripts/00_*` (scan), `01_*` (plan) y `02_*` (remediate), encuentra el archivo de reglas en `config/` y enmascara números de cuenta y correos en las salidas antes de pasar de una etapa a otra.

```bash
./test-control-plane.sh list-repos                   # lista los módulos clonados en $HOME y verifica que estén completos
./test-control-plane.sh scan-all                     # ejecuta el scan de todos los módulos
./test-control-plane.sh <NOMBRE_DEL_REPO> dry-run    # scan, plan y remediate en dry-run
./test-control-plane.sh <NOMBRE_DEL_REPO> apply      # lo mismo, aplicando las correcciones
```

También puedes ejecutar una sola etapa: `scan`, `plan`, `remediate-dry-run` o `remediate-apply`.

### Manos a la obra en AWS CloudShell

AWS CloudShell es una terminal en el navegador que ya viene autenticada, con la AWS CLI y Git instalados. Es la forma más rápida de probar toda la serie.

**1. Clona (o actualiza) los módulos de la serie en `$HOME`**

```bash
cd ~
for repo in $(gh repo list wagnermazevedo -L 100 --json name -q '.[].name' | grep -E '^AWS-.*Control-Plane'); do
    if [ -d "$repo/.git" ]; then
        git -C "$repo" pull --ff-only          # ya clonado: solo actualiza
    else
        gh repo clone "wagnermazevedo/$repo"   # primera vez: clona
    fi
done
```

El mismo comando sirve para la primera vez y para actualizar después. El `--ff-only` nunca mezcla cambios: si modificaste algún archivo localmente, Git te avisa y no toca ese repositorio.

(Si la GitHub CLI no está autenticada, ejecuta `gh auth login` antes. O clona solo el módulo que quieras con `git clone`.)

**2. Mira lo que se encontró**

```bash
chmod +x ~/AWS-Security-Control-Plane-Scripts/test-control-plane.sh
~/AWS-Security-Control-Plane-Scripts/test-control-plane.sh list-repos
```

**3. Prueba un módulo**

Cada módulo explica en su propio README cómo montar su laboratorio. Todos los comandos de la serie se ejecutan desde `$HOME`. Por ejemplo, para Security Hub:

```bash
cd ~
pip3 install --user -r ~/AWS-Security-Hub-Control-Plane/requirements.txt
python3 ~/AWS-Security-Hub-Control-Plane/scripts/99_securityhub_lab_setup.py --region us-east-1
~/AWS-Security-Control-Plane-Scripts/test-control-plane.sh AWS-Security-Hub-Control-Plane dry-run
```

⚠️ Usa siempre una cuenta (u organización) de pruebas. Los laboratorios crean problemas a propósito.

### Qué se guarda en cada ejecución

Cada ejecución guarda las salidas en una carpeta nueva, con fecha y hora en el nombre. **Nada se sobrescribe**, así el historial queda íntegro y cada ejecución se puede auditar por separado.

- **YAML:** la entrada de la etapa siguiente (scan a plan, plan a remediate).
- **JSON:** la fuente de la verdad, con los datos completos.
- **CSV:** listo para consultar en Amazon Athena.
- **Markdown:** un resumen para leer rápido.

### Cómo crear un módulo nuevo

1. Haz clic en **Use this template** aquí en GitHub.
2. Ponle al repositorio el nombre del dominio de seguridad que va a cubrir.
3. Escribe la lógica del dominio en `scanner/`, `remediate/` y `lab_insecure/`, con las etapas `scripts/00`, `01`, `02` y el setup `scripts/99`.
4. Ejecuta el `test-control-plane.sh` para validarlo de punta a punta.
5. Mantén el contrato y el formato de las salidas. Eso es lo que hace que todos los módulos hablen entre sí.

### Los episodios de la serie

| Ep. | Repositorio | De qué trata |
|---|---|---|
| 1 | [AWS Security Control Plane Scripts](https://github.com/wagnermazevedo/AWS-Security-Control-Plane-Scripts) | Este template: el contrato, las salidas y el orquestador |
| 2 | [AWS Security Hub as Control Plane](https://github.com/wagnermazevedo/AWS-Security-Hub-Control-Plane) | Security Hub como fuente de la verdad y de compliance |
| 3 | [AWS Governance as Control Plane](https://github.com/wagnermazevedo/AWS-Governance-as-Control-Plane) | Gobernanza en tres capas: Control Tower, AWS Config y SCPs como código |
| 4 | [AWS Data Protection as Control Plane](https://github.com/wagnermazevedo/AWS-Data-Protection-as-Control-Plane) | KMS, cifrado, S3, Macie y Secrets Manager |
| 5 | [AWS IAM & Identity as Control Plane](https://github.com/wagnermazevedo/AWS-IAM-Identity-as-Control-Plane) | Identidades, privilegios excesivos y CIEM |
| 6 | [AWS Credentials & Exposure Control Plane](https://github.com/wagnermazevedo/AWS-Credential-Exposure-Control-Plane) | Claves filtradas y credenciales expuestas |
| 7 | [AWS Network & Perimeter as Control Plane](https://github.com/wagnermazevedo/AWS-Network-Perimeter-as-Control-Plane) | Perímetro definido por software y tráfico de red |
| 8 | [AWS PaaS & Managed Services Control Plane](https://github.com/wagnermazevedo/AWS-PaaS-Managed-Services-Control-Plane) | Permisos en servicios administrados |
| 9 | [AWS Logging & Detection as Control Plane](https://github.com/wagnermazevedo/AWS-Logging-Detection-Control-Plane) | CloudTrail, GuardDuty y detección |
| 10 | [AWS Incident Response as Control Plane](https://github.com/wagnermazevedo/AWS-Incident-Response-Control-Plane) | Respuesta a incidentes y remediación automática |
| 11 | [AWS AI Agents & Shift-Left Control Plane](https://github.com/wagnermazevedo/AWS-AI-Agents-Shift-Left-Control-Plane) | Agentes de IA y seguridad antes del deploy |
| 12 | [AWS Compute & Containers as Control Plane](https://github.com/wagnermazevedo/AWS-Compute-Containers-Control-Plane) *(bonus)* | EC2, ECS, EKS y Lambda |

> Los repositorios se publican semana a semana, junto con cada episodio. Si un enlace todavía no abre, es porque el episodio aún no salió: vuelve la próxima semana.
