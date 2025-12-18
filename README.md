
# Задание 1. Разработка проверочного листа по безопасности данных
```markdown
[Карта безопасности данных](task1/mindmap.drawio)
```

# Задание 2. Разработка и заполнение проверочного листа по ИБ для бизнес-систем
```markdown
[Чек лист ИБ](task2/IB_check_list.md)
```

# Задание 3. Внешние интеграции
```markdown
[Диаграмма контекста](task3/C4-context.drawio)
[Диаграмма контейнеров обновленная](task3/C4-container-updated.drawio)

```

# Задание 4. Настройка RBAC в кубернетес кластере
```markdown
[список ролей и их описание](task4/Roles.md)

```
# Задание 5. Настройка политик безопасности
```markdown
[Network-policies](task5/network-policies.yaml)

```
Команды для запуска сервисов
kubectl run front-end-app --image=nginx --labels role=front-end --expose --port 80
kubectl run back-end-api-app --image=nginx --labels role=back-end-api --expose --port 80
kubectl run admin-front-end-app --image=nginx --labels role=admin-front-end --expose --port 80
kubectl run admin-back-end-api-app --image=nginx --labels role=admin-back-end-api --expose --port 80

Команды для тестирования политик
kubectl run test-front --rm -it --image=alpine --labels role=front-end -- sh
kubectl get pod front-end-app -o wide (результат ip-adress поды)
wget -qO- "ip-adress поды" --timeout=2
