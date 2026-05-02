# IndexIncidents.vue
Добавить
```javascript
const state = reactive({
    // Для каждого фильтра
    search_by_number: props.filters.filter?.search_by_number ?? '',
})
```

Добавить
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

Добавить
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