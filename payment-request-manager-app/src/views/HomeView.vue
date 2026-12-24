<script setup lang="ts">
import { reactive, ref, onMounted, computed, inject } from 'vue';
import { DataTable, Column, Select, Dialog, Message, Button, DatePicker, Drawer } from 'primevue';
import 'primeicons/primeicons.css';
import DetailsDialog from '../components/DetailsDialog.vue';
import type { Solicitacao, SolicitacaoCompleta, Filtro, CampoDetalhe } from '../types/solicitacao';
import solicitacaoServiceDefault, { solicitacaoServiceKey } from '../services/solicitacao.service';
import categoriaServiceDefault, { categoriaServiceKey } from '../services/categoria.service';
import type { Categoria } from '@/types/categoria.ts';
import FormSolicitacao from './FormSolicitacao.vue';

const solicitacaoService = inject(solicitacaoServiceKey, solicitacaoServiceDefault);
const categoriaService = inject(categoriaServiceKey, categoriaServiceDefault);

const loading = ref(false);
const message = ref('');
const messageSeverity = ref('');
const isMessageVisible = ref(false);
const numeroDaPagina = ref(0);
const numeroDeRegistros = ref(5);
let erro = reactive<any>(null);
const isError = ref(false);

let solicitacoes = reactive<Solicitacao[]>([]);
const totalRecords = ref(0);

const solicitacaoCompleta = ref<SolicitacaoCompleta>();
const camposDetalhes = computed<CampoDetalhe[]>(() => {
  if (!solicitacaoCompleta.value) {
    return [];
  }

  return [
    { titulo: 'Solicitante', valor: solicitacaoCompleta.value.nomeDoSolicitante },
    { titulo: 'CPF/CNPJ', valor: solicitacaoCompleta.value.cpfCnpj },
    { titulo: 'Data da Solicitação', valor: new Date(solicitacaoCompleta.value.dataSolicitacao).toLocaleDateString('pt-BR') },
    { titulo: 'Status', valor: solicitacaoCompleta.value.status },
    { titulo: 'Categoria', valor: solicitacaoCompleta.value.nomeDaCategoria },
    { titulo: 'Valor', valor: `R$ ${solicitacaoCompleta.value.valor.toFixed(2)}` },
    { titulo: 'Descrição', valor: solicitacaoCompleta.value.descricao },
  ];
});
const isVisibleDetailDialog = ref(false);
const isVisibleFilterDialog = ref(false);
const categorias = ref<Categoria[]>([]);
const filtro = reactive<Filtro>({
  status: undefined,
  dataInicial: undefined,
  dataFinal: undefined,
  categoria: undefined
});

const isVisibleCadastroDaSolicitacao = ref(false);

async function aplicarFiltros() {
  await listarDadosDasSolicitacoes();

  console.log("Is error true or false?", isError.value);
  if(!isError.value) {
    isVisibleFilterDialog.value = false;
  }
}

function limparFiltros() {
   filtro.status = undefined; 
   filtro.dataInicial = undefined; 
   filtro.dataFinal = undefined; 
   filtro.categoria = undefined; 
}

function onPage(event: any) {
  const { page, rows } = event;
  console.log(`Page: ${page}, Rows: ${rows}`);
  numeroDaPagina.value = page;
  numeroDeRegistros.value = rows;
  loading.value = true;
  listarDadosDasSolicitacoes().catch(error => {
    console.error("Erro ao listar solicitações:", error);
  });
  loading.value = false;
}

async function listarDadosDasSolicitacoes(): Promise<void> {
  console.log(`Buscando dados para página ${numeroDaPagina.value} com ${numeroDeRegistros.value} registros por página.`);

  isError.value = false;

  const resultado = await solicitacaoService.listarSolicitacoes({
    ...filtro,
    numeroDaPagina: numeroDaPagina.value,
    numeroDeElementosPorPagina: numeroDeRegistros.value,
  });

  if (resultado.erro) {
    erro = resultado.erro;
    isError.value = true;
    return;
  }

  solicitacoes.splice(0, solicitacoes.length, ...resultado.solicitacoes);
  totalRecords.value = resultado.totalRecords;
}


async function encontrarTodasCategorias(): Promise<void> {
  const resultado = await categoriaService.buscarTodasAsCategorias();
  categorias.value = resultado as Categoria[];  
}

async function atualizarStatusDaSolicitacao(id: number, novoStatus: string) {
    console.log(`Atualizando status da solicitação ${id} para ${novoStatus}`);
    console.log("isMessageVisible antes da atualização:", isMessageVisible.value);

    const resultado = await solicitacaoService.atualizarStatusDaSolicitacao(id, novoStatus);
  
    message.value = resultado.mensagem;
    messageSeverity.value = resultado.sucesso ? 'success' : 'error';
    isMessageVisible.value = true;

    await listarDadosDasSolicitacoes();
}

function carregarDetalhesDaSolicitacao(id: number) {
  solicitacaoService.buscarTodosOsDadosDaSolicitacao(id).then(dados => {
    if (dados) {
      solicitacaoCompleta.value = dados;
      isVisibleDetailDialog.value = true;
    }
  });
}

function showResponseMessage(text: string) {
  isVisibleCadastroDaSolicitacao.value = false;
  message.value = text;
  messageSeverity.value = "success";
  isMessageVisible.value = true;
}

onMounted(() => {
    listarDadosDasSolicitacoes().catch(error => {
      console.error("Erro ao listar solicitações:", error);
    });
    encontrarTodasCategorias().catch(error => {
      console.error("Erro ao obter categorias:", error);
    });

    if(history?.state?.mensagemDeCriacaoDaSolicitacao) {
      message.value = history.state.mensagemDeCriacaoDaSolicitacao;
      messageSeverity.value = "success";
      isMessageVisible.value = true;
    }
  });

</script>


<template>  
  <div id="message">
    <Message v-if="isMessageVisible" :severity="messageSeverity" closable @close="() => isMessageVisible = false">
      {{ message }}
    </Message>
  </div>

  <DataTable  :value="solicitacoes" :loading="loading"  paginator :rows="numeroDeRegistros" :totalRecords="totalRecords"  :lazy="true" @page="onPage($event)" >
    <template #header>
      <div class="table-header">
        <h2 data-cy="solicitacoes-de-pagamento-header">Solicitações de Pagamento</h2>
        <div style="display: flex; gap: 1rem;">
          <Button data-cy="filtrar-solicitacoes" label="Filtrar"  @click="isVisibleFilterDialog = true" icon="pi pi-filter" iconPos="right"/>
            <!-- <RouterLink to="/solicitacoes" > -->
              <Button data-cy="criar-solicitacao" label="Criar" icon="pi pi-plus-circle" iconPos="right" @click="isVisibleCadastroDaSolicitacao = true"></Button>
            <!-- </RouterLink> -->
        </div>
      </div>
    </template>

    <Column data-cy="nome-{{data.id}}" field="nomeDoSolicitante" header="Nome"></Column>
    <Column data-cy="cpfCnpj-{{data.id}}" field="cpfCnpj" header="CPF/CNPJ">
      <template #body="slotProps">
        {{ slotProps.data.cpfCnpj.replace(/^(\d{3})(\d{3})(\d{3})(\d{2})$/, '$1.$2.$3-$4').replace(/^(\d{2})(\d{3})(\d{3})(\d{4})(\d{2})$/, '$1.$2.$3/$4-$5') }}
      </template>
    </Column>
    <Column data-cy="categoria-{{data.id}}" field="nomeDaCategoria" header="Categoria"></Column>  
    <Column data-cy="status-{{data.id}}" field="status" header="Status">
      <template #body="{data}">
        <Select :data-cy="`status-${data.id}`" :options="['SOLICITADO', 'LIBERADO', 'APROVADO', 'REJEITADO', 'CANCELADO']" v-model="data.status" @change="atualizarStatusDaSolicitacao(data.id, data.status)" />
      </template>
    </Column>
    <Column data-cy="valor-{{data.id}}" field="valor" header="Valor">
      <template #body="slotProps">
        R$ {{slotProps.data.valor.toFixed(2)}}
      </template>
    </Column>
    <Column data-cy="detalhes-{{data.id}}" #body="{data}">
      <Button data-cy="detalhes-button-{{data.id}}"  label="Detalhes" class="p-button-info" icon="pi pi-info-circle" iconPos="right" @click="carregarDetalhesDaSolicitacao(data.id)"/>
    </Column>  
  </DataTable>

  <DetailsDialog
    v-model="isVisibleDetailDialog"
    :campos="camposDetalhes"
  />

  <Dialog v-model:visible="isVisibleFilterDialog" header="Filtrar Solicitações" modal>
    <div style="display: flex; flex-direction: column; gap: 1rem;">
      <label for="input-status" ><span><strong>Status</strong></span></label>
      <Select id="input-status" data-cy="status-filtro" v-model="filtro.status" placeholder="Status" :options="['SOLICITADO', 'LIBERADO', 'APROVADO', 'REJEITADO', 'CANCELADO']" />

      <span><strong>Período</strong></span>
      <div style="display: flex; gap: 1rem;">
        <DatePicker data-cy="data-inicial" v-model="filtro.dataInicial" placeholder="Data de Inicial" showIcon />
        <DatePicker data-cy="data-final" v-model="filtro.dataFinal" placeholder="Data de Final" showIcon />
      </div>
      <Message v-if="isError" severity="error" size="small" variant="simple" :life="10000">{{erro}}</Message>

      <label for="input-categoria" ><span><strong>Categoria</strong></span></label>
      <Select id="input-categoria" data-cy="categoria-filtro" v-model="filtro.categoria" placeholder="Categoria" :options="categorias" option-label="nome" option-value="nome" />
      <div style="display: flex; gap: 1rem; align-self: center;" >
        <Button data-cy="limpar-filtros" label="Limpar" icon="pi pi-filter-slash" iconPos="right" @click="limparFiltros" class="p-button-danger" />
        <Button data-cy="aplicar-filtros" label="Aplicar" icon="pi pi-filter-fill" iconPos="right" @click="aplicarFiltros" />
      </div>
    </div>
  </Dialog>

  <Drawer
    v-model:visible="isVisibleCadastroDaSolicitacao"
    header="Cadastro da Solicitação de Pagamento"
    position="right"
    :style="{ width: '60vw', maxWidth: '700px' }"
  >
    <FormSolicitacao  @close-form-drawer="(trueOrFalse) => isVisibleCadastroDaSolicitacao = trueOrFalse"  @response-message="showResponseMessage" />
  </Drawer>
  
</template>


<style scoped>
#message {
  margin: 20px auto;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}
</style>