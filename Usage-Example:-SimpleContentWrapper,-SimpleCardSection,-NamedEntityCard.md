![image](https://github.com/user-attachments/assets/4d713bfa-27a1-4899-ab55-19333ec911ba)

```vue
<script setup lang="ts">
const {
  items: pxNodes,
  fetchAll: fetchPxNodes,
  createItem: createPxNode,
  updateItem: updatePxNode,
  deleteItem: deletePxNode,
} = usePxNodes()

const {
  items: definitions,
  fetchAll: fetchDefinitions,
  updateItem: updateDefinition,
  deleteItem: deleteDefinition,
} = usePxComponentDefinitions()

onMounted(() => {
  fetchPxNodes()
  fetchDefinitions()
})

const editingId = ref<number | null>(null)
const defEditingId = ref<number | null>(null)

const newItem = ref<NamedEntity | null>(null)

function addItem() {
  newItem.value = { name: '', description: '' }
}

async function createItem(newEntityDraft: Partial<NamedEntity>) {
  await createPxNode(newEntityDraft)
  newItem.value = null
}

async function handleUpdate(id: number, namedEntityDraft: Partial<NamedEntity>) {
  await updatePxNode(id, { ...namedEntityDraft })
  editingId.value = null
}

async function handeDefinitionUpdate(id: number, namedEntityDraft: Partial<NamedEntity>) {
  await updateDefinition(id, { ...namedEntityDraft })
  defEditingId.value = null
}
</script>

<template>
  <div>
    <SimpleContentWrapper>
      <template #header>Nodes</template>

      <SimpleCardSection use-add-button @add-clicked="addItem">
        <div v-for="node in pxNodes" :key="node.id">
          <NamedEntityCard
            :named-entity="node"
            :is-being-edited="editingId === node.id"
            show-edit
            show-delete
            @edit="editingId = editingId === node.id ? null : node.id"
            @update="(namedEntityDraft) => handleUpdate(node.id, namedEntityDraft)"
            @delete="deletePxNode(node.id)"
          />
        </div>
        <div v-if="newItem">
          <NamedEntityCard
            :named-entity="newItem"
            :is-being-edited="true"
            @edit="newItem = null"
            @update="createItem"
            @delete="newItem = null"
          />
        </div>
      </SimpleCardSection>
    </SimpleContentWrapper>

    <SimpleContentWrapper>
      <template #header>Component Definitions</template>

      <SimpleCardSection>
        <div v-for="def in definitions" :key="def.id">
          <NamedEntityCard
            :named-entity="def"
            :is-being-edited="defEditingId === def.id"
            show-edit
            show-delete
            @edit="defEditingId = defEditingId === def.id ? null : def.id"
            @update="(namedEntityDraft) => handeDefinitionUpdate(def.id, namedEntityDraft)"
            @delete="deleteDefinition(def.id)"
          >
            {{ def.type }}
          </NamedEntityCard>
        </div>
      </SimpleCardSection>
    </SimpleContentWrapper>
  </div>
</template>

<style scoped></style>
```