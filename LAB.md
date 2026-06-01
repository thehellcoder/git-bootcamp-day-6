# LAB — день 6

## Базовая задача — `01-clean-history`

### Часть 0 — исследование пяти «грязных» коммитов

По одной строке на коммит — что он добавляет в проект:

| Коммит на `feat/rds` | Что добавляет (1 строка) |
|----------------------|--------------------------|
| `начало rds` | `В variables.tf добавлены переменные, вероятно для подключения к БД. Похоже, переменные параметризованы (заданы значения по умолчанию)` |
| `wip` | `В terraform.tfvars заменено значение переменной aws_region (eu-central-2 -> eu-central-1) и уточнены значения переменных для БД` |
| `fix` | `В main.tf описано желаемое состояние БД: вероятно, группа сетевой безопасности и параметры самого инстанса` |
| `sg для базы` | `В main.tf описано правило для облачного FW` |
| `аутпут готов` | `В outputs.tf задан отдаваемый наружу endpoint для БД` |

```bash
# команды, которыми смотрели:
# git alldogs
* 969830c (origin/feat/rds) аутпут готов                                                                                                       │
|  outputs.tf | 5 +++++                                                                                                                        │
|  1 file changed, 5 insertions(+)                                                                                                             │
* 8360d5a sg для базы                                                                                                                          │
|  main.tf | 9 +++++++++                                                                                                                       │
|  1 file changed, 9 insertions(+)                                                                                                             │
* 16157a6 fix                                                                                                                                  │
|  main.tf | 17 +++++++++++++++++                                                                                                              │
|  1 file changed, 17 insertions(+)                                                                                                            │
* 0369908 wip                                                                                                                                  │
|  terraform.tfvars | 6 +++++-                                                                                                                 │
|  1 file changed, 5 insertions(+), 1 deletion(-)                                                                                              │
* e3a141b начало rds                                                                                                                           │
|  variables.tf | 18 ++++++++++++++++++                                                                                                        │
|  1 file changed, 18 insertions(+)                                                                                                            │
* e18b12c (HEAD -> main, origin/main, origin/HEAD) feat(outputs): expose public IP and instance ID  
# git show за каждый хэш на feat/rds
```

### Часть 1 — `rebase -i`

Какие команды в редакторе использовали для каждого из 5 коммитов и почему:

| Исходное сообщение | Команда (`reword`/`fixup`/`squash`/…) | Зачем |
|--------------------|----------------------------------------|-------|
| начало rds | `reword` | `Описание не очень, надо переписать -> коммит 1` |
| wip | `fixup` | `По-моему, связан с предыдущим -> коммит 1` |
| fix | `reword` | `Мне кажется, тут сущность описывается с другой стороны -> коммит 2` |
| sg для базы | `fixup` | `Правит тот же файл, что предудыщий -> коммит 2` |
| аутпут готов | `fixup` | `Вроде бы тоже про сеть -> коммит 2` |

**Чем `fixup` отличается от `squash` (почти своими словами):**

оба варианта объединяют коммит с предыдущим, но fixup откидывает сообщение текущего коммита, а squash - склеивает текущее сообщение с предыдущим.


```bash
# git log --oneline feat/rds после rebase

* cc5d62c (HEAD -> feat/rds) refactor(rds): add network settings                                                                               │
* 644a2fb feat(rds): add vars for cloud DB project                                                                                             │
| * 969830c (origin/feat/rds) аутпут готов                                                                                                     │
| * 8360d5a sg для базы                                                                                                                        │
| * 16157a6 fix                                                                                                                                │
| * 0369908 wip                                                                                                                                │
| * e3a141b начало rds                                                                                                                         │
|/                                                                                                                                             │
* e18b12c (origin/main, origin/HEAD, main) feat(outputs): expose public IP and instance ID                                                     │
* 99ba77f feat(compute): add EC2 instance and key pair                                                                                         │
* 9f4b838 feat(network): add VPC, subnets and security groups                                                                                  │
* cb013f5 init: scaffold terraform project structure  
```

### Часть 2 — cherry-pick

- Хеш хотфикса на `main`: `718dd2b`
- Хеш cherry-pick коммита на `release/1.0`: `4abb618`
- Почему хеши разные: `Не уверен, но кажется, что родитель у фикса и черри-пикнутого фикса один. Но хэш по идее считается еще от даты и сообщения коммита. Если не лезть под капот гита, то остальные параметры одинаковые.`

```bash
# git log --oneline release/1.0 -3
4abb618 (HEAD -> release/1.0) fix(compute): upgrade instance_type from t2.micro to t3.micro                                                    │
e18b12c (origin/main, origin/HEAD) feat(outputs): expose public IP and instance ID                                                             │
99ba77f feat(compute): add EC2 instance and key pair    
```

---

Жесточайше цейтнотим, задачки со звёздочкам будем решать в отпуске... :(
