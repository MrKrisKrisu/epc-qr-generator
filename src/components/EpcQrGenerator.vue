<template>
  <div>
    <!-- Eingabeformular -->
    <template v-if="!showResult">
      <!-- Empfängerdaten -->
      <v-card class="mb-4" elevation="2">
        <v-card-title class="text-h6">
          <v-icon start>mdi-bank</v-icon>
          Empfängerdaten
        </v-card-title>
        <v-card-text>
          <v-text-field
            v-model="form.name"
            label="Empfängername"
            prepend-inner-icon="mdi-account"
            variant="outlined"
            density="comfortable"
            :rules="[rules.required, rules.maxLength70]"
            counter="70"
            class="mb-3"
          />

          <v-text-field
            v-model="form.iban"
            label="IBAN"
            prepend-inner-icon="mdi-credit-card"
            variant="outlined"
            density="comfortable"
            :rules="[rules.required, rules.iban]"
            @input="formatIban"
            class="mb-3"
          />

          <v-text-field
            v-model="form.bic"
            label="BIC (optional)"
            prepend-inner-icon="mdi-bank-transfer"
            variant="outlined"
            density="comfortable"
            :rules="[rules.bic]"
          />
        </v-card-text>
      </v-card>

      <!-- Zahlungsdaten -->
      <v-card class="mb-4" elevation="2">
        <v-card-title class="text-h6">
          <v-icon start>mdi-cash</v-icon>
          Zahlungsdaten
        </v-card-title>
        <v-card-text>
          <v-text-field
            v-model="form.amount"
            label="Betrag (EUR)"
            prepend-inner-icon="mdi-currency-eur"
            variant="outlined"
            density="comfortable"
            type="number"
            step="0.01"
            min="0.01"
            max="999999999.99"
            :rules="[rules.required, rules.amount]"
            class="mb-3"
          />

          <v-text-field
            v-model="form.reference"
            label="Verwendungszweck (optional)"
            prepend-inner-icon="mdi-text"
            variant="outlined"
            density="comfortable"
            :rules="[rules.maxLength140]"
            counter="140"
          />
        </v-card-text>
      </v-card>

      <!-- Button -->
      <v-btn
        color="primary"
        size="large"
        :disabled="!isFormValid"
        prepend-icon="mdi-qrcode"
        block
        @click="generateQR"
      >
        QR-Code erstellen
      </v-btn>
    </template>

    <!-- QR-Code Ergebnis -->
    <template v-else>
      <v-card class="result-card" elevation="3">
        <v-card-title class="text-h6 text-center bg-primary text-white">
          <v-icon start>mdi-qrcode</v-icon>
          Mit Banking App scannen
        </v-card-title>

        <v-card-text class="pa-4">
          <div class="qr-container mb-4">
            <canvas ref="qrCanvas" />
          </div>

          <v-divider class="mb-4" />

          <v-list density="compact">
            <v-list-item>
              <template #prepend>
                <v-icon color="primary">mdi-account</v-icon>
              </template>
              <v-list-item-title>Empfänger</v-list-item-title>
              <v-list-item-subtitle>{{ form.name }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item>
              <template #prepend>
                <v-icon color="primary">mdi-credit-card</v-icon>
              </template>
              <v-list-item-title>IBAN</v-list-item-title>
              <v-list-item-subtitle>{{ form.iban }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item v-if="form.bic">
              <template #prepend>
                <v-icon color="primary">mdi-bank-transfer</v-icon>
              </template>
              <v-list-item-title>BIC</v-list-item-title>
              <v-list-item-subtitle>{{ form.bic }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item>
              <template #prepend>
                <v-icon color="primary">mdi-currency-eur</v-icon>
              </template>
              <v-list-item-title>Betrag</v-list-item-title>
              <v-list-item-subtitle>{{ formatAmount(form.amount) }} EUR</v-list-item-subtitle>
            </v-list-item>

            <v-list-item v-if="form.reference">
              <template #prepend>
                <v-icon color="primary">mdi-text</v-icon>
              </template>
              <v-list-item-title>Verwendungszweck</v-list-item-title>
              <v-list-item-subtitle>{{ form.reference }}</v-list-item-subtitle>
            </v-list-item>
          </v-list>
        </v-card-text>

        <v-card-actions class="pa-4 pt-0 flex-column ga-2">
          <v-btn
            color="primary"
            variant="outlined"
            block
            prepend-icon="mdi-download"
            @click="downloadQR"
          >
            QR-Code herunterladen
          </v-btn>
          <v-btn
            color="secondary"
            variant="text"
            block
            prepend-icon="mdi-arrow-left"
            @click="backToForm"
          >
            Neuen QR-Code erstellen
          </v-btn>
        </v-card-actions>
      </v-card>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from 'vue'
import QRCode from 'qrcode'

const STORAGE_KEY = 'epc-qr-data'

const form = ref({
  name: '',
  iban: '',
  bic: '',
  amount: '',
  reference: ''
})

const showResult = ref(false)
const qrCanvas = ref(null)

const rules = {
  required: v => !!v || 'Pflichtfeld',
  maxLength70: v => !v || v.length <= 70 || 'Maximal 70 Zeichen',
  maxLength140: v => !v || v.length <= 140 || 'Maximal 140 Zeichen',
  iban: v => {
    if (!v) return true
    const cleaned = v.replace(/\s/g, '').toUpperCase()
    return /^[A-Z]{2}[0-9]{2}[A-Z0-9]{4,30}$/.test(cleaned) || 'Ungültige IBAN'
  },
  bic: v => {
    if (!v) return true
    return /^[A-Z]{6}[A-Z0-9]{2}([A-Z0-9]{3})?$/.test(v.toUpperCase()) || 'Ungültiger BIC'
  },
  amount: v => {
    if (!v) return true
    const num = parseFloat(v)
    return (num > 0 && num <= 999999999.99) || 'Betrag muss zwischen 0.01 und 999999999.99 liegen'
  }
}

const isFormValid = computed(() => {
  const { name, iban, amount } = form.value
  if (!name || !iban || !amount) return false
  if (name.length > 70) return false

  const cleanedIban = iban.replace(/\s/g, '').toUpperCase()
  if (!/^[A-Z]{2}[0-9]{2}[A-Z0-9]{4,30}$/.test(cleanedIban)) return false

  const num = parseFloat(amount)
  if (isNaN(num) || num <= 0 || num > 999999999.99) return false

  if (form.value.bic && !/^[A-Z]{6}[A-Z0-9]{2}([A-Z0-9]{3})?$/.test(form.value.bic.toUpperCase())) {
    return false
  }

  if (form.value.reference && form.value.reference.length > 140) return false

  return true
})

const formatIban = () => {
  let value = form.value.iban.replace(/\s/g, '').toUpperCase()
  form.value.iban = value.replace(/(.{4})/g, '$1 ').trim()
}

const formatAmount = (amount) => {
  return parseFloat(amount).toFixed(2).replace('.', ',')
}

const generateEpcString = () => {
  const cleanedIban = form.value.iban.replace(/\s/g, '').toUpperCase()
  const bic = form.value.bic ? form.value.bic.toUpperCase() : ''
  const amount = parseFloat(form.value.amount).toFixed(2)

  const lines = [
    'BCD',
    '002',
    '1',
    'SCT',
    bic,
    form.value.name.substring(0, 70),
    cleanedIban,
    'EUR' + amount,
    '',
    '',
    form.value.reference ? form.value.reference.substring(0, 140) : '',
    ''
  ]

  return lines.join('\n')
}

const saveData = () => {
  const dataToSave = {
    name: form.value.name,
    iban: form.value.iban,
    bic: form.value.bic
  }
  localStorage.setItem(STORAGE_KEY, JSON.stringify(dataToSave))
}

const generateQR = async () => {
  saveData()

  const epcString = generateEpcString()
  showResult.value = true

  await nextTick()

  if (qrCanvas.value) {
    QRCode.toCanvas(qrCanvas.value, epcString, {
      width: 280,
      margin: 2,
      errorCorrectionLevel: 'M'
    })
  }
}

const downloadQR = () => {
  if (!qrCanvas.value) return

  const link = document.createElement('a')
  link.download = `epc-qr-${form.value.name.replace(/\s+/g, '-')}.png`
  link.href = qrCanvas.value.toDataURL('image/png')
  link.click()
}

const backToForm = () => {
  showResult.value = false
}

const loadSavedData = () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      const data = JSON.parse(saved)
      form.value.name = data.name || ''
      form.value.iban = data.iban || ''
      form.value.bic = data.bic || ''
    } catch (e) {
      console.error('Fehler beim Laden der gespeicherten Daten', e)
    }
  }
}

onMounted(() => {
  loadSavedData()
})
</script>
