<script setup lang="ts">
import { useInputFormatting } from "../composables/useInputFormatting";
import { useToast } from "../composables/useToast";
import { GENDER_OPTIONS } from "#shared/utils/commonOptions";

const props = defineProps<{
  initial?: Record<string, any>;
  submitLabel?: string;
}>();
const emit = defineEmits<{ submit: [data: Record<string, any>] }>();
const { add: addToast } = useToast();
const {
  formatBrazilPhoneInput,
  formatCepInput,
  formatCpfInput,
  isValidBrazilCpf,
  isBrazilCountry,
  normalizeText,
  isValidBirthDate,
  isValidBrazilCep,
  isValidBrazilPhone,
  isValidEmail,
  onlyDigits,
} = useInputFormatting();

const f = reactive({
  name: "",
  rg: "",
  gender: "",
  cpf: "",
  birth_date: "",
  phone: "",
  email: "",
  send_email: true,
  zipcode: "",
  street: "",
  district: "",
  house_number: "",
  additional_info: "",
  country: "",
  state: "",
  city: "",
  medical_history: "",
});
if (props.initial) Object.assign(f, props.initial);

const { data: countries } = await useFetch<any[]>(
  "https://servicodados.ibge.gov.br/api/v1/localidades/paises",
);
const states = ref<any[]>([]);
const cities = ref<any[]>([]);
const cepLookupStatus = ref<"idle" | "loading" | "found" | "not-found" | "error">("idle");
const cepStateBeingApplied = ref<string | null>(null);
let cepLookupRequestId = 0;
let cityLoadRequestId = 0;
let countryLoadRequestId = 0;
let lastRequestedCep = "";
const sortByName = <T extends { nome: string }>(items: T[]) =>
  [...items].sort((a, b) => a.nome.localeCompare(b.nome, "pt-BR"));
const isBrazilPatient = computed(() => isBrazilCountry(f.country));
const isInternationalPatient = computed(() => {
  const country = normalizeText(f.country, { titleCase: true });
  return Boolean(country) && !isBrazilCountry(country);
});

const loadCitiesForState = async (uf: string) => {
  const requestId = ++cityLoadRequestId;
  const result = await $fetch<any[]>(
    `https://servicodados.ibge.gov.br/api/v1/localidades/estados/${encodeURIComponent(uf)}/municipios`,
  );

  if (
    requestId !== cityLoadRequestId ||
    !isBrazilPatient.value ||
    f.state !== uf
  ) {
    return;
  }

  cities.value = sortByName(result);
};

const lookupBrazilCep = async (value: unknown, force = false) => {
  const digits = onlyDigits(value);
  if (!isBrazilPatient.value || digits.length !== 8) return;
  if (!force && lastRequestedCep === digits) return;

  lastRequestedCep = digits;
  const requestId = ++cepLookupRequestId;
  cepLookupStatus.value = "loading";

  try {
    const address = await $fetch<{
      cep?: string;
      logradouro?: string;
      bairro?: string;
      localidade?: string;
      uf?: string;
      erro?: boolean;
    }>(`https://viacep.com.br/ws/${digits}/json/`);

    if (
      requestId !== cepLookupRequestId ||
      !isBrazilPatient.value ||
      onlyDigits(f.zipcode) !== digits
    ) {
      return;
    }

    if (address.erro || !address.uf || !address.localidade) {
      cepLookupStatus.value = "not-found";
      return;
    }

    const uf = address.uf.toUpperCase();
    const cityList = await $fetch<any[]>(
      `https://servicodados.ibge.gov.br/api/v1/localidades/estados/${encodeURIComponent(uf)}/municipios`,
    );

    if (
      requestId !== cepLookupRequestId ||
      !isBrazilPatient.value ||
      onlyDigits(f.zipcode) !== digits
    ) {
      return;
    }

    cityLoadRequestId++;
    cities.value = sortByName(cityList);
    cepStateBeingApplied.value = uf;
    f.street = address.logradouro ?? "";
    f.district = address.bairro ?? "";
    f.state = uf;
    f.city = address.localidade;
    if (address.cep) f.zipcode = formatCepInput(address.cep);

    await nextTick();
    if (cepStateBeingApplied.value === uf) cepStateBeingApplied.value = null;
    cepLookupStatus.value = "found";
  } catch {
    if (requestId === cepLookupRequestId) cepLookupStatus.value = "error";
  }
};

watch(
  () => f.country,
  async (name) => {
    const requestId = ++countryLoadRequestId;
    const country = normalizeText(name, { titleCase: true });
    const brazilCountry = isBrazilCountry(name);
    const internationalCountry = Boolean(country) && !brazilCountry;

    if (brazilCountry) {
      const stateList = await $fetch<any[]>(
        "https://servicodados.ibge.gov.br/api/v1/localidades/estados",
      );
      if (requestId !== countryLoadRequestId || !isBrazilPatient.value) return;
      states.value = sortByName(stateList);
      if (f.state) {
        await loadCitiesForState(f.state);
      } else {
        f.city = "";
        cityLoadRequestId++;
        cities.value = [];
      }

      const formattedCpf = formatCpfInput(f.cpf);
      if (formattedCpf !== f.cpf) f.cpf = formattedCpf;

      const formattedPhone = formatBrazilPhoneInput(f.phone);
      if (formattedPhone !== f.phone) f.phone = formattedPhone;

      const formattedZipcode = formatCepInput(f.zipcode);
      if (formattedZipcode !== f.zipcode) f.zipcode = formattedZipcode;
      return;
    }

    cityLoadRequestId++;
    states.value = [];
    cities.value = [];

    if (!internationalCountry) {
      const formattedCpf = formatCpfInput(f.cpf);
      if (formattedCpf !== f.cpf) f.cpf = formattedCpf;

      const formattedPhone = formatBrazilPhoneInput(f.phone);
      if (formattedPhone !== f.phone) f.phone = formattedPhone;

      const formattedZipcode = formatCepInput(f.zipcode);
      if (formattedZipcode !== f.zipcode) f.zipcode = formattedZipcode;
    }
  },
  { immediate: true },
);

watch(
  () => f.state,
  async (uf) => {
    if (!isBrazilPatient.value) return;
    if (cepStateBeingApplied.value === uf) return;
    f.city = "";
    if (!uf) {
      cityLoadRequestId++;
      cities.value = [];
      return;
    }
    await loadCitiesForState(uf);
  },
);

watch(
  () => f.phone,
  (value) => {
    if (isInternationalPatient.value) return;
    const formatted = formatBrazilPhoneInput(value);
    if (formatted !== value) f.phone = formatted;
  },
  { immediate: true },
);

watch(
  () => f.zipcode,
  (value) => {
    if (isInternationalPatient.value) return;
    const formatted = formatCepInput(value);
    if (formatted !== value) f.zipcode = formatted;
  },
  { immediate: true },
);

watch(
  [() => f.zipcode, isBrazilPatient],
  ([zipcode, isBrazil]) => {
    if (!isBrazil) {
      cepLookupRequestId++;
      lastRequestedCep = "";
      cepLookupStatus.value = "idle";
      return;
    }

    const digits = onlyDigits(zipcode);
    if (digits.length !== 8) {
      cepLookupRequestId++;
      lastRequestedCep = "";
      cepLookupStatus.value = "idle";
      return;
    }

    void lookupBrazilCep(zipcode);
  },
);

const cepLookupMessage = computed(() => {
  if (cepLookupStatus.value === "loading") return "Consultando CEP...";
  if (cepLookupStatus.value === "found") return "Endereço preenchido pelo CEP.";
  if (cepLookupStatus.value === "not-found") return "CEP não encontrado.";
  if (cepLookupStatus.value === "error") return "Não foi possível consultar o CEP.";
  return "";
});

watch(
  () => f.cpf,
  (value) => {
    if (isInternationalPatient.value) return;
    const formatted = formatCpfInput(value);
    if (formatted !== value) f.cpf = formatted;
  },
  { immediate: true },
);

const submitForm = () => {
  const mustApplyBrazilRules = !isInternationalPatient.value;
  const normalizedName = normalizeText(f.name, { titleCase: true });
  const normalizedEmail = normalizeText(f.email);

  if (!normalizedName) {
    addToast("Nome é obrigatório.", "error");
    return;
  }

  if (f.send_email && !normalizedEmail) {
    addToast("E-mail é obrigatório para receber notificações.", "error");
    return;
  }

  if (normalizedEmail && !isValidEmail(normalizedEmail)) {
    addToast("E-mail inválido. Informe um e-mail válido.", "error");
    return;
  }

  if (f.birth_date && !isValidBirthDate(f.birth_date)) {
    addToast("Data de nascimento inválida.", "error");
    return;
  }

  if (mustApplyBrazilRules) {
    if (!normalizeText(f.phone)) {
      addToast("Telefone é obrigatório para pacientes brasileiros.", "error");
      return;
    }

    if (!isValidBrazilPhone(f.phone)) {
      addToast(
        "Telefone inválido. Use um telefone brasileiro válido.",
        "error",
      );
      return;
    }
  }

  if (isBrazilPatient.value) {
    if (!normalizeText(f.zipcode)) {
      addToast("CEP é obrigatório para pacientes brasileiros.", "error");
      return;
    }

    if (!isValidBrazilCep(f.zipcode)) {
      addToast("CEP inválido. Use o formato 00000-000.", "error");
      return;
    }
  }

  if (mustApplyBrazilRules && f.cpf && !isValidBrazilCpf(f.cpf)) {
    addToast("CPF inválido. Verifique os dígitos informados.", "error");
    return;
  }

  const payload = {
    ...f,
    name: normalizedName,
    email: normalizedEmail,
    rg: normalizeText(f.rg),
    gender: normalizeText(f.gender, { titleCase: true }),
    cpf: mustApplyBrazilRules ? formatCpfInput(f.cpf) : normalizeText(f.cpf),
    birth_date: normalizeText(f.birth_date),
    phone: mustApplyBrazilRules
      ? formatBrazilPhoneInput(f.phone)
      : normalizeText(f.phone),
    zipcode: mustApplyBrazilRules
      ? formatCepInput(f.zipcode)
      : normalizeText(f.zipcode),
    street: normalizeText(f.street, { titleCase: true }),
    district: normalizeText(f.district, { titleCase: true }),
    house_number: normalizeText(f.house_number),
    additional_info: normalizeText(f.additional_info, { titleCase: true }),
    country: normalizeText(f.country, { titleCase: true }),
    state: isInternationalPatient.value
      ? normalizeText(f.state, { titleCase: true })
      : (normalizeText(f.state)?.toUpperCase() ?? ""),
    city: normalizeText(f.city, { titleCase: true }),
    medical_history: normalizeText(f.medical_history),
  };

  emit("submit", payload);
};
</script>

<template>
  <form @submit.prevent="submitForm">
    <div class="form-group">
      <label for="name">Nome *</label>
      <input
        id="name"
        v-model="f.name"
        placeholder="Nome completo"
        required
        autocomplete="name"
      />
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="email">E-mail</label>
        <input
          id="email"
          v-model="f.email"
          type="email"
          placeholder="paciente@email.com"
          autocomplete="email"
        />
        <div class="email-notifications">
          <input type="checkbox" id="pe" v-model="f.send_email" checked="false" />
          <label for="pe">Receber e-mails</label>
        </div>
      </div>
      <div class="form-group">
        <label for="phone">Telefone{{ isInternationalPatient ? "" : " *" }}</label>
        <input
          id="phone"
          v-model="f.phone"
          :required="!isInternationalPatient"
          type="tel"
          inputmode="tel"
          :placeholder="
            isInternationalPatient
              ? 'Telefone local ou internacional'
              : 'Ex: +55 11 91234-5678'
          "
          autocomplete="tel"
        />
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="cpf">{{ isInternationalPatient ? "CPF (documento nacional)" : "CPF" }}</label>
        <input
          id="cpf"
          v-model="f.cpf"
          :inputmode="isInternationalPatient ? 'text' : 'numeric'"
          :maxlength="isInternationalPatient ? 32 : 14"
          :placeholder="
            isInternationalPatient ? 'Documento nacional' : '000.000.000-00'
          "
          autocomplete="off"
        />
      </div>
      <div class="form-group">
        <label for="rg">RG</label>
        <input id="rg" v-model="f.rg" placeholder="RG" autocomplete="off" />
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="gender">Gênero</label>
        <select id="gender" v-model="f.gender" autocomplete="off">
          <option value="">Selecione</option>
          <option
            v-for="gender in GENDER_OPTIONS"
            :key="gender"
            :value="gender"
          >
            {{ gender }}
          </option>
        </select>
      </div>
      <div class="form-group">
        <label for="birth_date">Data de Nascimento</label>
        <input id="birth_date" v-model="f.birth_date" type="date" autocomplete="bday" />
      </div>
    </div>
    <h2 class="patient-address-subtitle">Endereço do paciente</h2>
    <div class="form-row patient-country-row">
      <div class="form-group patient-country-field">
        <label for="country">País</label>
        <select id="country" v-model="f.country" autocomplete="country">
          <option value="">Selecione</option>
          <option v-for="c in countries" :key="c.id['M49']" :value="c.nome">
            {{ c.nome }}
          </option>
        </select>
      </div>
    </div>
    <div class="form-row patient-zipcode-row">
      <div class="form-group">
        <label for="zipcode">{{ isInternationalPatient ? "Código Postal" : isBrazilPatient ? "CEP *" : "CEP" }}</label>
        <input
          id="zipcode"
          v-model="f.zipcode"
          :disabled="!f.country"
          :required="isBrazilPatient"
          :inputmode="isInternationalPatient ? 'text' : 'numeric'"
          :placeholder="
            isInternationalPatient ? 'ZIP / Código postal' : '00000-000'
          "
          autocomplete="postal-code"
        />
        <p
          v-if="isBrazilPatient && cepLookupMessage"
          class="cep-lookup-status"
          role="status"
        >
          {{ cepLookupMessage }}
          <button
            v-if="cepLookupStatus === 'error'"
            type="button"
            class="cep-retry-button"
            @click="lookupBrazilCep(f.zipcode, true)"
          >
            Tentar novamente
          </button>
        </p>
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="street">Rua</label>
        <input id="street" v-model="f.street" placeholder="Rua" autocomplete="street-address" />
      </div>
      <div class="form-group">
        <label for="house_number">Número</label>
        <input id="house_number" v-model="f.house_number" placeholder="Nº" autocomplete="street-address" />
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="district">Bairro</label>
        <input id="district" v-model="f.district" placeholder="Bairro" autocomplete="address-level3" />
      </div>
      <div class="form-group">
        <label for="additional_info">Complemento</label>
        <input id="additional_info" v-model="f.additional_info" placeholder="Apto, Bloco..." autocomplete="address-line2" />
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label for="state">Estado</label>
        <select
          v-if="isBrazilPatient"
          id="state"
          v-model="f.state"
          :disabled="!states.length"
          autocomplete="address-level1"
        >
          <option value="">Selecione</option>
          <option v-for="s in states" :key="s.id" :value="s.sigla">
            {{ s.nome }}
          </option>
        </select>
        <input
          v-else
          id="state"
          v-model="f.state"
          placeholder="Estado / Província / Região"
          autocomplete="address-level1"
        />
      </div>
      <div class="form-group">
        <label for="city">Cidade</label>
        <select
          v-if="isBrazilPatient"
          id="city"
          v-model="f.city"
          :disabled="!cities.length"
          autocomplete="address-level2"
        >
          <option value="">Selecione</option>
          <option v-for="c in cities" :key="c.id" :value="c.nome">
            {{ c.nome }}
          </option>
        </select>
        <input v-else id="city" v-model="f.city" placeholder="Cidade" autocomplete="address-level2" />
      </div>
    </div>
    <div class="form-group">
      <label for="medical_history">Histórico Médico</label>
      <textarea
        id="medical_history"
        v-model="f.medical_history"
        placeholder="Observações clínicas..."
        rows="4"
      >
      </textarea>
    </div>
    <button type="submit">{{ submitLabel ?? "Salvar" }}</button>
  </form>
</template>

<style scoped>
.email-notifications {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.email-notifications input {
  width: auto;
  margin: 0;
}

.email-notifications label {
  margin: 0;
}

.patient-country-row {
  grid-template-columns: minmax(0, 1fr);
}

.patient-zipcode-row {
  grid-template-columns: minmax(0, 1fr);
}

.patient-country-field {
  width: min(100%, 28rem);
  justify-self: center;
}

.patient-address-subtitle {
  margin: 0;
  color: var(--c-muted);
  font-size: 1rem;
  font-weight: 600;
  text-align: center;
}

.cep-lookup-status {
  margin: 0.35rem 0 0;
  color: var(--c-muted);
  font-size: 0.875rem;
}

.cep-retry-button {
  margin-left: 0.5rem;
}
</style>
