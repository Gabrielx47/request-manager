<script setup lang="ts">
import { ref, onMounted, reactive, inject } from 'vue';
import { Button, Select, DatePicker, InputNumber, InputText, Message } from 'primevue';
import type { NovaSolicitacao } from '@/types/solicitacao';
import type { Categoria } from '@/types/categoria';
import type { Solicitante } from '@/types/solicitante';
import type { CamposErros } from '@/types/solicitacao';
import solicitacaoServiceDefault, { solicitacaoServiceKey } from '../services/solicitacao.service';
import categoriaServiceDefault, { categoriaServiceKey } from '../services/categoria.service';
import solicitanteServiceDefault, { solicitanteServiceKey } from '../services/solicitante.service';

const solicitacaoService = inject(solicitacaoServiceKey, solicitacaoServiceDefault);
const categoriaService = inject(categoriaServiceKey, categoriaServiceDefault);
const solicitanteService = inject(solicitanteServiceKey, solicitanteServiceDefault);

const emit = defineEmits(['closeFormDrawer', 'responseMessage']);

function fecharDrawer() {
  emit('closeFormDrawer', false);
}

function enviarMensagemDeResposta(mensagem: string) {
  emit('responseMessage', mensagem);
}

const novaSolicitacao = reactive<NovaSolicitacao>({
    descricao: undefined,
    valor: undefined,
    dataDaSolicitacao: undefined,
    status: undefined,
    categoria_id: undefined,
    solicitante_id: undefined
});

const erros = reactive<CamposErros>({
    descricao: undefined,
    valor: undefined,
    dataSolicitacao: undefined,
    status: undefined,
    categoria_id: undefined,
    solicitante_id: undefined
});

const categorias = ref<Categoria[]>([]);
const solicitantes = ref<Solicitante[]>([]);

async function obterCategorias(): Promise<void> {
  categorias.value = await categoriaService.buscarTodasAsCategorias();
}

async function obterSolicitantes(): Promise<void> {
  solicitantes.value = await solicitanteService.buscarTodosOsSolicitantes();
}

async function criarNovaSolicitacao() {
  const resultado = await solicitacaoService.criarNovaSolicitacao({
    descricao: novaSolicitacao.descricao,
    valor: novaSolicitacao.valor,
    dataSolicitacao: novaSolicitacao.dataDaSolicitacao,
    status: novaSolicitacao.status,
    categoria_id: novaSolicitacao.categoria_id,
    solicitante_id: novaSolicitacao.solicitante_id,
  });

  if (resultado.sucesso) {
    console.log("Solicitação criada:" + resultado.mensagem);
    enviarMensagemDeResposta(resultado.mensagem);
    fecharDrawer();
    return;
  }

  if (!resultado.sucesso) {
    const errosApi = resultado.erros ?? {};
    erros.dataSolicitacao = errosApi.dataSolicitacao;
    erros.descricao = errosApi.descricao;
    erros.categoria_id = errosApi.categoria_id;
    erros.solicitante_id = errosApi.solicitante_id;
    erros.status = errosApi.status;
    erros.valor = errosApi.valor;
  }

  setTimeout(() => {
    erros.dataSolicitacao = '';
    erros.descricao = '';
    erros.categoria_id = '';
    erros.solicitante_id = '';
    erros.status = '';
    erros.valor = '';
  }, 10000);
}

onMounted(() => {
  obterCategorias().catch(error => {
    console.error("Erro ao obter categorias:", error);
  });
  obterSolicitantes().catch(error => {
    console.error("Erro ao obter solicitantes:", error);
  });
});
</script>

<template>
  <div id="formNewRequest">
    <div class="fields">
      <div style="width: 100%;" >
        <label data-cy="cpf-cnpj-label" for="cpfCnpj">CPF/CNPJ</label>
        <Select data-cy="cpf-cnpj-field" id="cpfCnpj" style="width: 100%;" placeholder="Selecione" :options="solicitantes" option-label="cpfCnpj" option-value="id" v-model="novaSolicitacao.solicitante_id" @change="erros.solicitante_id = ''">
        <template #option="slotProps">
          <div>
            {{ slotProps.option.cpfCnpj.replace(/^(\d{3})(\d{3})(\d{3})(\d{2})$/, '$1.$2.$3-$4').replace(/^(\d{2})(\d{3})(\d{3})(\d{4})(\d{2})$/, '$1.$2.$3/$4-$5') }}
          </div>
        </template>
      </Select>
        <Message data-cy="message-solicitante" v-if="erros.solicitante_id" severity="error" size="small" variant="simple" :life="10000">{{erros.solicitante_id}}</Message>
      </div>
      
      <div style="width: 100%;">
        <label data-cy="data-da-solicitacao-label" for="dataDaSolicitacao">Data</label>
        <DatePicker data-cy="data-da-solicitacao-field" id="dataDaSolicitacao" style="width: 100%;" v-model="novaSolicitacao.dataDaSolicitacao" placeholder="AAAA-MM-DD" showIcon dateFormat="yy-mm-dd"/>
        <Message data-cy="message-data-da-solicitacao" v-if="erros.dataSolicitacao" severity="error" size="small" variant="simple" :life="10000" >{{erros.dataSolicitacao}}</Message>
      </div>
    </div>

    <div class="fields">
      <div style="width: 100%;">
        <label data-cy="status-label" for="status">Status</label>
        <Select data-cy="status-field" id="status" style="width: 100%;" placeholder="Selecione" :options="['SOLICITADO']" v-model="novaSolicitacao.status" />
        <Message data-cy="message-status" v-if="erros.status" severity="error" size="small" variant="simple" :life="10000" >{{erros.status}}</Message>
      </div>
      
      <div style="width: 100%;">
        <label data-cy="categoria-label" for="categoria">Categoria</label>
        <Select data-cy="categoria-field" id="categoria" style="width: 100%;" placeholder="Selecione" :options="categorias" option-label="nome" option-value="id" v-model="novaSolicitacao.categoria_id" />
        <Message data-cy="message-categoria" v-if="erros.categoria_id" severity="error" size="small" variant="simple" :life="10000" >{{erros.categoria_id}}</Message>
      </div>
    </div>

    <div class="fields">
      <div style="width: 100%;">
        <label data-cy="descricao-label" for="descricao">Descrição</label>
        <InputText data-cy="descricao-field" id="descricao" style="width: 100%;" placeholder="Descreva" v-model="novaSolicitacao.descricao" />
        <Message data-cy="message-descricao" v-if="erros.descricao" severity="error" size="small" variant="simple" :life="10000">{{erros.descricao}}</Message>
      </div>

      <div style="width: 100%;">
        <label data-cy="valor-label" for="valor">Valor</label>
        <InputNumber data-cy="valor-field" id="valor" style="width: 100%;" mode="currency" currency="BRL" placeholder="R$" v-model="novaSolicitacao.valor" />
        <Message data-cy="message-valor" v-if="erros.valor" severity="error" size="small" variant="simple" :life="10000">{{erros.valor}}</Message>
      </div>
    </div>
  </div>
  
  <div style="display: flex; margin-top: 1rem; gap: 1rem; justify-content: end; margin-right: 5rem;">
    <Button data-cy="voltar-button" label="Voltar" class="p-button-danger" @click="fecharDrawer" />
    <Button data-cy="salvar-button" label="Salvar" @click="criarNovaSolicitacao" />
  </div>
</template>

<style scoped>
#formNewRequest{
  display: flex;
  flex-direction: column;
  row-gap: 1rem;
}

.fields{
  display: flex;
  gap: 1rem;
}

</style>