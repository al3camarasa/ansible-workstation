# CLAUDE.md

Playbooks de Ansible que agregan aplicaciones y configuración propias a una estación de trabajo Ubuntu. Se corren después de los de `ansible-devops-workstation` (repo base, de otro autor). El alta de un equipo nuevo está en `README.md`.

## Comandos

Usar siempre el venv de Ansible 2.18, `/usr/local/venv-ansible-2.18/bin/`:

```bash
# Sintaxis
/usr/local/venv-ansible-2.18/bin/ansible-playbook -i inventario/hosts site.yml --syntax-check

# Simulación de una parte (cambiar "notebook" por el archivo del equipo)
/usr/local/venv-ansible-2.18/bin/ansible-playbook -i inventario/hosts site.yml \
  --extra-vars "@inventario/host_vars/notebook" --limit localhost --check --diff --tags battery
```

- El `--extra-vars "@inventario/host_vars/<equipo>"` es obligatorio: el host del inventario es `localhost`, así que Ansible no carga ese archivo por su cuenta.
- Sin `--check` se modifica esta misma máquina, y sin `--tags` `all.yml` además actualiza todos los paquetes del sistema. No correrlo así sin que lo pidan.

## Lo que git no muestra

- `inventario/hosts` e `inventario/host_vars/` están ignorados: tienen datos reales del equipo. No copiar sus valores a archivos versionados; documentar las variables nuevas en `README.md`.
- `custom/` es otro repo git, anidado. Es privado y este repo es público: sus cambios se commitean ahí y acá no se versiona nada de esa carpeta. Si `custom/all.yml` no existe, `site.yml` usa `custom_vacio.yml`.
- `roles/` se descarga con `ansible-galaxy install -r requirements.yml -p roles/`. No editarlo a mano.

## Convenciones

- Lo opcional se activa definiendo su variable en `host_vars` (`when: tlp_batteries is defined`), no con listas de herramientas.
- Nombres de tareas con prefijo del componente: `"devops | kubectl | Create a symlink"`.
- Las tareas de solo lectura que alimentan a otras llevan `check_mode: false`, para que `--check` funcione.
- `devops.yml` ya tiene `become: true`; lo que se instala en el home del usuario necesita `become_user: "{{ devops_user_name }}"`.
