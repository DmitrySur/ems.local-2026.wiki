# IndexIncidents.vue
1. Добавить
```javascript
const state = reactive({
    // Для каждого фильтра
    search_by_number: props.filters.filter?.search_by_number ?? '',
})
```

2. Добавить
```javascript
watch(
    () => props.filters,
    (filters) => {
        // Для каждого фильтра
        state.search_by_number = filters.filter?.search_by_number ?? ''
    },
    {deep: true, immediate: true}
)
```

3. Добавить
```javascript
function buildQuery(page = 1) {
    const query = {
        page,
        per_page: state.per_page,
    }

    if (state.sort) {
        query.sort = state.sort
    }

    const filters = {}
    // Для каждого фильтра
    if (state.search_by_number) {
        filters.search_by_number = state.search_by_number
    }

    if (Object.keys(filters).length) {
        query.filter = filters
    }

    return query
}
```
# IncidentSearchInToolbar.vue
4. Добавить
```javascript
//Названия фильтров для чипсов
const filterLabels = {
    // Для каждого фильтра
    search_by_number: 'Номер',
}
```
5. Добавить
```javascript
//Значение для сброса по умолчанию
const filterDefaults = {
    search_by_number: null,
}
```

