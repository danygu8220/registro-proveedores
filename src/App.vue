<template>
  <div class="min-vh-100 d-flex flex-column bg-light">
    <header class="bg-black text-white py-2">
      <div class="container d-flex justify-content-between align-items-center">
        <div class="d-flex align-items-center">
          <img src="https://chiapas.gob.mx/media/escudo-chiapas.png" height="25" class="me-2">
          <span class="small fw-bold">chiapas.gob.mx</span>
        </div>
        <nav class="d-none d-md-flex gap-3 small align-items-center">
          <span>Trámites</span><span>Gobierno</span><span>Participa</span><i class="bi bi-search"></i>
        </nav>
      </div>
    </header>

    <div class="header-sec border-bottom shadow-sm">
      <div class="container py-3">
        <h5 class="fw-bold m-0 text-dark">Secretaría de Finanzas</h5>
      </div>
    </div>

    <main class="container my-5 flex-grow-1">
      <div class="row justify-content-center">
        <div class="col-lg-10">
          <div class="card shadow-sm border-0">
            <div class="card-body p-4 p-md-5">
              <h2 class="color-tinto fw-bold mb-4 text-center">Registro de Proveedores – México</h2>
              
              <form @submit.prevent="handleSubmit">
                
                <section class="mb-5">
                  <h5 class="border-bottom pb-2 mb-4 color-tinto fw-bold">🧾 Datos Fiscales</h5>
                  <div class="row g-3">
                    <div class="col-md-12 mb-2">
                      <label class="form-label d-block fw-bold">Tipo de Proveedor</label>
                      <div class="form-check form-check-inline">
                        <input class="form-check-input" type="radio" v-model="form.tipoPersona" value="Fisica" id="pf">
                        <label class="form-check-label" for="pf">Persona Física</label>
                      </div>
                      <div class="form-check form-check-inline">
                        <input class="form-check-input" type="radio" v-model="form.tipoPersona" value="Moral" id="pm">
                        <label class="form-check-label" for="pm">Persona Moral</label>
                      </div>
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">Razón Social (Como aparece en SAT)</label>
                      <input v-model="form.razonSocial" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">Nombre Comercial</label>
                      <input v-model="form.nombreComercial" type="text" class="form-control rounded-0">
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">RFC</label>
                      <input v-model="form.rfc" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Régimen Fiscal</label>
                      <input v-model="form.regimenFiscal" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Uso de CFDI</label>
                      <input v-model="form.usoCFDI" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-12">
                      <label class="form-label small fw-bold">Actividad Económica (Giro)</label>
                      <textarea v-model="form.giro" class="form-control rounded-0" rows="2" required></textarea>
                    </div>
                  </div>
                </section>

                <section class="mb-5">
                  <h5 class="border-bottom pb-2 mb-4 color-tinto fw-bold">📍 Domicilio Fiscal</h5>
                  <div class="row g-3">
                    <div class="col-md-8">
                      <label class="form-label small fw-bold">Calle y Número</label>
                      <input v-model="form.domicilio.calle" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Colonia</label>
                      <input v-model="form.domicilio.colonia" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Municipio o Alcaldía</label>
                      <input v-model="form.domicilio.municipio" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Estado</label>
                      <input v-model="form.domicilio.estado" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Código Postal</label>
                      <input v-model="form.domicilio.cp" type="text" class="form-control rounded-0" required>
                    </div>
                  </div>
                </section>

                <section class="mb-5">
                  <h5 class="border-bottom pb-2 mb-4 color-tinto fw-bold">💳 Datos Bancarios</h5>
                  <div class="row g-3">
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">Banco</label>
                      <input v-model="form.banco.nombre" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">CLABE Interbancaria (18 dígitos)</label>
                      <input v-model="form.banco.clabe" type="text" maxlength="18" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-8">
                      <label class="form-label small fw-bold">Titular de la cuenta</label>
                      <input v-model="form.banco.titular" type="text" class="form-control rounded-0" required>
                    </div>
                    <div class="col-md-4">
                      <label class="form-label small fw-bold">Moneda</label>
                      <select v-model="form.banco.moneda" class="form-select rounded-0">
                        <option>MXN</option>
                        <option>USD</option>
                      </select>
                    </div>
                  </div>
                </section>

                <section class="mb-5">
                  <h5 class="border-bottom pb-2 mb-4 color-tinto fw-bold">📑 Información Adicional</h5>
                  <div class="row g-3">
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">Condiciones de pago (días)</label>
                      <input v-model="form.condicionesPago" type="text" class="form-control rounded-0">
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-bold">Tiempo de entrega</label>
                      <input v-model="form.tiempoEntrega" type="text" class="form-control rounded-0">
                    </div>
                  </div>
                </section>

                <div class="alert alert-warning py-2 small">
                  <strong>Nota:</strong> Por el momento este es el front-end. Los archivos PDF se habilitarán en la siguiente etapa.
                </div>

                <div class="d-grid gap-2 mb-5">
  <button type="submit" class="btn btn-tinto text-white fw-bold py-3 shadow">
    FINALIZAR REGISTRO Y GUARDAR
  </button>
</div>

              </form>
            </div>
          </div>
        </div>
      </div>
    </main>

    <footer class="footer-pattern text-white">
      <div class="container py-5">
        <div class="row align-items-center">
          <div class="col-md-4 text-center text-md-start mb-4">
            <div class="fw-bold">SECRETARÍA DE FINANZAS</div>
            <div class="small opacity-75">Gobierno de Chiapas 2024 - 2030</div>
          </div>
          <div class="col-md-4 text-center mb-4">
            <p class="mb-1 fw-bold small">Lic. Manuel Francisco Antonio Pariente Gavito</p>
            <div class="d-flex justify-content-center gap-3 fs-5">
              <i class="bi bi-facebook text-white"></i><i class="bi bi-twitter-x text-white"></i>
            </div>
          </div>
          <div class="col-md-4 text-center text-md-end x-small opacity-75">
            <p class="mb-0">Bulevar Andrés Serra Rojas No. 1090, Torre Chiapas</p>
            <p class="mb-0">Tuxtla Gutiérrez, Chiapas</p>
            <p class="mb-0">Conmutador: (961) 69 149 00</p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const form = ref({
  tipoPersona: 'Moral',
  razonSocial: '',
  nombreComercial: '',
  rfc: '',
  regimenFiscal: '',
  usoCFDI: '',
  giro: '',
  domicilio: { calle: '', colonia: '', municipio: '', estado: '', cp: '' },
  banco: { nombre: '', clabe: '', titular: '', moneda: 'MXN' },
  condicionesPago: '',
  tiempoEntrega: ''
});

const handleSubmit = () => {
  console.log("Datos capturados:", form.value);
  alert("Datos listos. El siguiente paso es conectarlos con Firebase.");
};
</script>

<style>
.header-sec { background-color: #f4f2ee; }
/* Color Tinto Institucional basado en tus imágenes */
.color-tinto { color: #333333; }
.btn-tinto { 
  background-color: #00A189 !important; 
  border: none;
}
.btn-tinto:hover {
  background-color: #D80073 !important;
}

/* Ajuste para que el formulario no se corte */
main {
  min-height: 400px;
  display: block !important;
}
.footer-pattern { background-color: #333333; }
.x-small { font-size: 0.75rem; }
</style>