<script setup>
import axiosInstance from "@/services/http";
import { FilterMatchMode } from "@primevue/core/api";
import { useToast } from "primevue/usetoast";
import { onMounted, ref } from "vue";

// fajalead
let clientes = ref([]);

// carregamento
let carregamento = ref(true);

onMounted(() => {
    axiosInstance
        .get("/clientes/")
        .then((response) => {
            clientes.value = response.data.data;
        })
        .catch((error) => {
            console.error("Erro: ", error);
        })
        .finally(() => {
            carregamento.value = false;
        });
});

const toast = useToast();
const dt = ref();
const products = ref();
const productDialog = ref(false);
const deleteProductDialog = ref(false);
const deleteProductsDialog = ref(false);
const product = ref({});
const selectedProducts = ref();
const filters = ref({
    global: { value: null, matchMode: FilterMatchMode.CONTAINS },
});
const submitted = ref(false);
const statuses = ref([
    { label: "INSTOCK", value: "instock" },
    { label: "LOWSTOCK", value: "lowstock" },
    { label: "OUTOFSTOCK", value: "outofstock" },
]);

// função para formatar valor
function formatarValor(valor) {
    if (!valor) return "R$ 0,00";

    return Number(valor).toLocaleString("pt-BR", {
        style: "currency",
        currency: "BRL",
    });
}

function openNew() { }

function hideDialog() {
    productDialog.value = false;
    submitted.value = false;
}

function confirmDeleteProduct(prod) {
    product.value = prod;
    deleteProductDialog.value = true;
}

function deleteProduct() {
    axiosInstance
        .delete(`/clientes/${product.value.id}`)
        .then((response) => {
            clientes.value = clientes.value.filter(
                (c) => c.id !== product.value.id,
            );

            deleteProductDialog.value = false;
            product.value = {};

            toast.add({
                severity: "success",
                summary: "Sucesso",
                detail: response.data.message,
                life: 3000,
            });
        })
        .catch((error) => {
            console.error("Erro: ", error);
            toast.add({
                severity: "error",
                summary: "Erro",
                detail: "Cliente não foi deletado",
                life: 3000,
            });
        });
}

function exportCSV() {
    dt.value.exportCSV();
}

function confirmDeleteSelected() {
    deleteProductsDialog.value = true;
}

function deleteSelectedProducts() {
    products.value = products.value.filter(
        (val) => !selectedProducts.value.includes(val),
    );
    deleteProductsDialog.value = false;
    selectedProducts.value = null;
    toast.add({
        severity: "success",
        summary: "Successful",
        detail: "Products Deleted",
        life: 3000,
    });
}

// modal editar
const modalVisivel = ref(false);
const clienteSelecionado = ref(null);

function abrirModalEditar(lead) {
    modalVisivel.value = true;
    clienteSelecionado.value = { ...lead };
}

function fecharModal() {
    modalVisivel.value = false;
    clienteSelecionado.value = null;
}

async function salvarCliente() {
    try {
        const response = await axiosInstance.put('/clientes/' + clienteSelecionado.value.id, clienteSelecionado.value);
        fecharModal();
        toast.add({
            severity: 'success',
            summary: 'Sucesso',
            detail: response.data.message,
            life: 3000
        });
        clientes.value = clientes.value.filter(c => c.id != response.data.data.id)
        clientes.value.push(response.data.data)

    } catch (error) {
        console.log('erro ao editar', error);
    }
}

// modal cadastro
let loading = ref(false);

async function cadastrarCliente() {

    loading.value = true;
    objCliente.value.numero = objCliente.value.numero.replace(/\D/g, "");

    try {
        const response = await axiosInstance.post('/clientes/', objCliente.value);
        fecharModalCadastro();
        toast.add({
            severity: 'success',
            summary: 'Sucesso',
            detail: response.data.message,
            life: 3000
        });

        clientes.value.push(response.data.data)
        objCliente.value.id = null;
        objCliente.value.nome = "";
        objCliente.value.numero = "";
        objCliente.value.plano = "";
        objCliente.value.mensalidade = "";
        objCliente.value.observacoes = "";

    } catch (error) {
        console.log('erro ao cadastrar', error);
        toast.add({
            severity: "error",
            summary: "Erro",
            detail: "Erro na validação, preencha todos os campos",
            life: 3000,
        });

    } finally {
        loading.value = false;
    }
}

const modalCadastroVisivel = ref(false);

function abrirModalCadastro() {
    modalCadastroVisivel.value = true;
}

function fecharModalCadastro() {
    modalCadastroVisivel.value = false;
}

let objCliente = ref({
    id: null,
    nome: "",
    numero: "",
    plano: "",
    mensalidade: "",
    observacoes: "",
});
</script>

<template>
    <!-- tela de carregamento -->
    <div class="flex flex-col justify-center items-center h-screen" v-if="carregamento">
        <div class="animate-spin rounded-full h-4 w-4 border-t-2 border-b-2 border-blue-500"></div>
    </div>
    <div v-if="!carregamento">
        <div class="card">
            <Toolbar class="mb-6">
                <template #start>
                    <Button label="Novo" icon="pi pi-plus" severity="secondary" class="mr-2"
                        @click="abrirModalCadastro" />
                    <Button label="Deletar" icon="pi pi-trash" severity="secondary" @click="confirmDeleteSelected"
                        :disabled="!selectedProducts || !selectedProducts.length
                            " />
                </template>

                <template #end>
                    <Button label="Exportar" icon="pi pi-upload" severity="secondary" @click="exportCSV($event)" />
                </template>
            </Toolbar>

            <DataTable ref="dt" v-model:selection="selectedProducts" :value="clientes" dataKey="id" :paginator="true"
                :rows="10" :filters="filters"
                paginatorTemplate="FirstPageLink PrevPageLink PageLinks NextPageLink LastPageLink CurrentPageReport RowsPerPageDropdown"
                :rowsPerPageOptions="[5, 10, 25]"
                currentPageReportTemplate="Mostrando {first} de {last} de {totalRecords} clientes">
                <template #header>
                    <div class="flex flex-wrap gap-2 items-center justify-between">
                        <h4 class="m-0">Clientes</h4>
                        <IconField>
                            <InputIcon>
                                <i class="pi pi-search" />
                            </InputIcon>
                            <InputText v-model="filters['global'].value" placeholder="Pesquisar..." />
                        </IconField>
                    </div>
                </template>

                <Column selectionMode="multiple" style="width: 3rem" :exportable="false"></Column>
                <Column field="nome" header="Nome do cliente" sortable style="min-width: 12rem"></Column>
                <Column field="numero" header="numero" sortable style="min-width: 16rem"></Column>
                <Column field="plano" header="Plano" sortable style="min-width: 10rem"></Column>
                <Column field="mensalidade" header="Mensalidade" sortable style="min-width: 10rem">
                    <template #body="slotProps">
                        {{ formatarValor(slotProps.data.mensalidade) }}
                    </template>
                </Column>
                <Column :exportable="false" style="min-width: 12rem">
                    <template #body="slotProps">
                        <Button icon="pi pi-pencil" outlined rounded class="mr-2"
                            @click="abrirModalEditar(slotProps.data)" />
                        <Button icon="pi pi-trash" outlined rounded severity="danger"
                            @click="confirmDeleteProduct(slotProps.data)" />
                    </template>
                </Column>
            </DataTable>
        </div>

        <Dialog v-model:visible="deleteProductDialog" :style="{ width: '450px' }" header="Confirmação" :modal="true">
            <div class="flex items-center gap-4">
                <i class="pi pi-exclamation-triangle text-3xl!" />
                <span v-if="clientes">Tem certeza que deseja deletar?</span>
            </div>
            <template #footer>
                <Button label="Não" icon="pi pi-times" text @click="deleteProductDialog = false" />
                <Button label="Sim" icon="pi pi-check" @click="deleteProduct" />
            </template>
        </Dialog>

        <Dialog v-model:visible="deleteProductsDialog" :style="{ width: '450px' }" header="Confirm" :modal="true">
            <div class="flex items-center gap-4">
                <i class="pi pi-exclamation-triangle text-3xl!" />
                <span v-if="product">Are you sure you want to delete the selected
                    products?</span>
            </div>
            <template #footer>
                <Button label="No" icon="pi pi-times" text @click="deleteProductsDialog = false" />
                <Button label="Yes" icon="pi pi-check" text @click="deleteSelectedProducts" />
            </template>
        </Dialog>

        <Dialog v-model:visible="modalVisivel" :style="{ width: '450px' }" header="Editar cliente" :modal="true"
            @hide="fecharModal">
            <div class="flex flex-col gap-6" v-if="clienteSelecionado">
                <div>
                    <label for="nome" class="block font-bold mb-3">Nome</label>
                    <InputText id="nome" v-model.trim="clienteSelecionado.nome" required="true" autofocus fluid />
                </div>
                <div>
                    <label for="numero" class="block font-bold mb-3">Número</label>
                    <InputText id="numero" v-model.trim="clienteSelecionado.numero" required="true" fluid />
                </div>
                <div>
                    <label for="plano" class="block font-bold mb-3">Plano</label>
                    <InputText id="plano" v-model.trim="clienteSelecionado.plano" required="true" fluid />
                </div>
                <div>
                    <label for="mensalidade" class="block font-bold mb-3">Mensalidade</label>
                    <InputNumber
                        v-model="clienteSelecionado.mensalidade"
                        placeholder="Digite o valor da mensalidade..."
                        mode="currency"
                        currency="BRL"
                        locale="pt-BR"
                    />
                </div>
                <div>
                    <label for="observacoes" class="block font-bold mb-3">Observação</label>
                    <Textarea id="observacoes" v-model="clienteSelecionado.observacoes" rows="3" cols="20" fluid />
                </div>
            </div>

            <template #footer>
                <Button label="Cancelar" icon="pi pi-times" text @click="fecharModal" />
                <Button label="Salvar" icon="pi pi-check" @click="salvarCliente" />
            </template>
        </Dialog>

        <Dialog v-model:visible="modalCadastroVisivel" :style="{ width: '450px' }" header="Adicionar cliente" :modal="true"
            @hide="fecharModalCadastro">
            <div class="flex flex-col gap-6">
                <div>
                    <label for="nome" class="block font-bold mb-3">Nome do cliente</label>
                    <InputText id="nome" v-model.trim="objCliente.nome" required="true" autofocus fluid />
                </div>
                <div>
                    <label for="numero" class="block font-bold mb-3">Número</label>
                    <InputMask id="numero" mask="99 9999-9999" v-model.trim="objCliente.numero" required="true"  fluid />
                </div>
                <div>
                    <label for="plano" class="block font-bold mb-3">Plano</label>
                    <InputText id="plano" v-model.trim="objCliente.plano" required="true" fluid />
                </div>
                <div>
                    <label for="mensalidade" class="block font-bold mb-3">Mensalidade</label>
                    <InputNumber
                        v-model="objCliente.mensalidade"
                        mode="currency"
                        currency="BRL"
                        locale="pt-BR"
                    />
                </div>
                <div>
                    <label for="observacoes" class="block font-bold mb-3">Observação</label>
                    <Textarea id="observacoes" v-model="objCliente.observacoes" rows="3" cols="20" fluid />
                </div>
            </div>

            <template #footer>
                <Button label="Cancelar" icon="pi pi-times" text @click="fecharModalCadastro" />
                <Button label="Salvar" :disabled="loading" icon="pi pi-check" @click="cadastrarCliente" />
            </template>
        </Dialog>

    </div>
</template>
