<template>
 <Header />
 <div class="container">
  <Balance :total="+total" />
  <IncomeExpensation :income="+income" :expenses="+expenses" />
  <TransactionList :transactions="transactions" @transactionDeleted="handleTransactionDeleted"/>
  <AddTransaction @transactionSubmitted="handleTransactionSubmitted" />
 </div>
</template>

<script setup>
import Header from '@/components/Header.vue';
import Balance from '@/components/Balance.vue';
import IncomeExpensation from '@/components/IncomeExpensations.vue'
import TransactionList from './components/TransactionList.vue';
import AddTransaction from './components/AddTransaction.vue';
import { useToast } from 'vue-toastification';
const toast = useToast();

import { ref, computed, onMounted } from 'vue';

const transactions = ref([])

onMounted(()=>{
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));
  if(savedTransactions){
    transactions.value = savedTransactions
  }
})

    const total = computed(() => {
      return transactions.value.reduce((acc, transaction) => {
        return acc + transaction.amount;
      }, 0).toFixed(2)
    })

    const income = computed(() => {
      return transactions.value.filter((transaction) => transaction.amount > 0).reduce((acc, transaction) =>{
        return acc + transaction.amount
      }, 0).toFixed(2)
    })

    const expenses = computed(() => {
      return transactions.value.filter((transaction) => transaction.amount < 0).reduce((acc, transaction) =>{
        return acc + transaction.amount;
      }, 0).toFixed(2)
    })

    const handleTransactionSubmitted = (transactionData) => {
      transactions.value.push({
        id: generateUniqueId(),
        text: transactionData.text,
        amount: transactionData.amount
      });

      savedTransactionsToLocalStorge();

      toast.success('Transaction added')

    }

    //greate unique ID
    const generateUniqueId = () => {
      return Math.floor(Math.random() * 1000000)
    }

    const handleTransactionDeleted = (id) => {
      transactions.value = transactions.value.filter(
        (transaction) => transaction.id !== id
      )

      savedTransactionsToLocalStorge()

      toast.success('Transaction deleted')
    }

    const savedTransactionsToLocalStorge = () => {
      localStorage.setItem('transactions', JSON.stringify(transactions.value))
    }
</script>