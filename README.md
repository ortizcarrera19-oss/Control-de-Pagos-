import React, { useState, useMemo } from 'react';
import { 
  Plus, 
  Search, 
  Filter, 
  Trash2, 
  Edit3, 
  CheckCircle2, 
  AlertTriangle, 
  TrendingUp, 
  DollarSign, 
  User, 
  Tag, 
  Calendar, 
  Check, 
  X, 
  Wallet, 
  PieChart as PieIcon, 
  BarChart3, 
  Info,
  Layers,
  ChevronDown
} from 'lucide-react';

// Datos iniciales idénticos a los de la imagen
const INITIAL_PAYMENTS = [
  {
    id: '1',
    servicio: 'Teléfono Rodrigo',
    descripcion: 'Línea principal con datos ilimitados.',
    categoria: 'Personal',
    responsable: 'Rodrigo',
    monto: 39.90,
    vencimiento: '2026-06-01',
    diaRecordatorio: 25,
    medioPago: 'Yape',
    estado: 'PAGADO',
    fechaPago: '2026-06-11',
    tags: ['Celular', 'Mensual']
  },
  {
    id: '2',
    servicio: 'Quavii Gas Natural_Casa',
    descripcion: 'Recibo mensual de gas natural domiciliario.',
    categoria: 'Personal',
    responsable: 'Rodrigo',
    monto: 25.00,
    vencimiento: '2026-06-04',
    diaRecordatorio: 25,
    medioPago: 'Yape',
    estado: 'PAGADO',
    fechaPago: '2026-06-11',
    tags: ['Gas', 'Casa']
  },
  {
    id: '3',
    servicio: 'Teléfono Griselda',
    descripcion: 'Pago realizado puntual mediante aplicación.',
    categoria: 'Personal',
    responsable: 'Mamá',
    monto: 39.90,
    vencimiento: '2026-06-09',
    diaRecordatorio: 25,
    medioPago: 'Yape',
    estado: 'PAGADO',
    fechaPago: '2026-06-09',
    tags: ['Celular', 'Mamá']
  },
  {
    id: '4',
    servicio: 'Agua casa',
    descripcion: 'Sedapal recibo del mes.',
    categoria: 'Servicios básicos',
    responsable: 'Papá',
    monto: 10.00,
    vencimiento: '2026-06-14',
    diaRecordatorio: 10,
    medioPago: 'Efectivo',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Agua', 'Servicio Público']
  },
  {
    id: '5',
    servicio: 'Teléfono abuela',
    descripcion: 'Plan básico prepago abuelita.',
    categoria: 'Personal',
    responsable: 'Rodrigo',
    monto: 31.90,
    vencimiento: '2026-06-15',
    diaRecordatorio: 10,
    medioPago: 'Plin',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Celular', 'Abuela']
  },
  {
    id: '6',
    servicio: 'Luz casa',
    descripcion: 'Recibo Enel retrasado, regularizar lo antes posible.',
    categoria: 'Servicios básicos',
    responsable: 'Rodrigo',
    monto: 162.60,
    vencimiento: '2026-06-19',
    diaRecordatorio: 10,
    medioPago: 'Yape',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Electricidad', 'Casa']
  },
  {
    id: '7',
    servicio: 'Luz negocio Bazar Grissell',
    descripcion: 'Sub-recibo comercial de luz.',
    categoria: 'Negocio',
    responsable: 'Grissell',
    monto: 20.50,
    vencimiento: '2026-06-19',
    diaRecordatorio: 10,
    medioPago: 'Yape',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Electricidad', 'Negocio']
  },
  {
    id: '8',
    servicio: 'Internet de casa',
    descripcion: 'Fibra óptica WIN.',
    categoria: 'Servicios básicos',
    responsable: 'Rodrigo',
    monto: 89.00,
    vencimiento: '2026-06-28',
    diaRecordatorio: 25,
    medioPago: 'Yape',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Internet', 'Fibra']
  },
  {
    id: '9',
    servicio: 'Universidad',
    descripcion: 'Cuota mensual de estudios.',
    categoria: 'Educación',
    responsable: 'Rodrigo',
    monto: 550.00,
    vencimiento: '2026-06-30',
    diaRecordatorio: 24,
    medioPago: 'Banco',
    estado: 'PENDIENTE',
    fechaPago: null,
    tags: ['Estudios', 'Mensual']
  }
];

const CATEGORIAS_COLORES = {
  'Personal': 'bg-blue-50 text-blue-700 border-blue-200',
  'Servicios básicos': 'bg-teal-50 text-teal-700 border-teal-200',
  'Negocio': 'bg-purple-50 text-purple-700 border-purple-200',
  'Educación': 'bg-indigo-50 text-indigo-700 border-indigo-200',
  'Otros': 'bg-slate-50 text-slate-700 border-slate-200'
};

const MEDIOS_PAGO = ['Yape', 'Plin', 'Efectivo', 'Banco', 'Tarjeta'];

export default function App() {
  const [payments, setPayments] = useState(INITIAL_PAYMENTS);
  const [searchTerm, setSearchTerm] = useState('');
  const [filterCategoria, setFilterCategoria] = useState('Todas');
  const [filterResponsable, setFilterResponsable] = useState('Todos');
  const [filterEstado, setFilterEstado] = useState('Todos');
  
  // Modales y Formularios
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editingPayment, setEditingPayment] = useState(null);
  
  // Estado del Formulario
  const [formData, setFormData] = useState({
    servicio: '',
    descripcion: '',
    categoria: 'Personal',
    responsable: '',
    monto: '',
    vencimiento: '',
    diaRecordatorio: 15,
    medioPago: 'Yape',
    estado: 'PENDIENTE',
    tagsInput: '',
  });

  // Fecha simulada de control para coincidir con el flujo (12 de junio de 2026)
  const HOY = new Date('2026-06-12');

  // Funciones de utilidad para cálculo de fechas
  const obtenerDiasRestantes = (vencimientoStr) => {
    const vDate = new Date(vencimientoStr);
    const diffTime = vDate - HOY;
    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
    return diffDays;
  };

  const formatearFecha = (fechaStr) => {
    if (!fechaStr) return '-';
    const date = new Date(fechaStr);
    const meses = ['ene', 'feb', 'mar', 'abr', 'may', 'jun', 'jul', 'ago', 'sep', 'oct', 'nov', 'dic'];
    return `${date.getDate()} de ${meses[date.getMonth()]}`;
  };

  // Cálculos estadísticos
  const stats = useMemo(() => {
    const total = payments.reduce((acc, curr) => acc + curr.monto, 0);
    const pagado = payments.filter(p => p.estado === 'PAGADO').reduce((acc, curr) => acc + curr.monto, 0);
    const pendiente = total - pagado;
    const countPendientes = payments.filter(p => p.estado === 'PENDIENTE').length;
    const proximosAVencer = payments.filter(p => {
      if (p.estado !== 'PENDIENTE') return false;
      const dias = obtenerDiasRestantes(p.vencimiento);
      return dias >= 0 && dias <= 5;
    }).length;

    return { total, pagado, pendiente, countPendientes, proximosAVencer };
  }, [payments]);

  // Lista de Categorías y Responsables únicos para filtros
  const categoriasUnicas = useMemo(() => {
    return ['Todas', ...new Set(payments.map(p => p.categoria))];
  }, [payments]);

  const responsablesUnicos = useMemo(() => {
    return ['Todos', ...new Set(payments.map(p => p.responsable))];
  }, [payments]);

  // Filtrado de la lista de pagos
  const filteredPayments = useMemo(() => {
    return payments.filter(p => {
      const matchSearch = p.servicio.toLowerCase().includes(searchTerm.toLowerCase()) || 
                          p.descripcion.toLowerCase().includes(searchTerm.toLowerCase()) ||
                          p.tags.some(tag => tag.toLowerCase().includes(searchTerm.toLowerCase()));
      const matchCat = filterCategoria === 'Todas' || p.categoria === filterCategoria;
      const matchResp = filterResponsable === 'Todos' || p.responsable === filterResponsable;
      const matchEst = filterEstado === 'Todos' || p.estado === filterEstado;
      
      return matchSearch && matchCat && matchResp && matchEst;
    });
  }, [payments, searchTerm, filterCategoria, filterResponsable, filterEstado]);

  // Manejadores de eventos del formulario
  const handleOpenAdd = () => {
    setEditingPayment(null);
    setFormData({
      servicio: '',
      descripcion: '',
      categoria: 'Personal',
      responsable: '',
      monto: '',
      vencimiento: '',
      diaRecordatorio: 15,
      medioPago: 'Yape',
      estado: 'PENDIENTE',
      tagsInput: '',
    });
    setIsModalOpen(true);
  };

  const handleOpenEdit = (payment) => {
    setEditingPayment(payment);
    setFormData({
      servicio: payment.servicio,
      descripcion: payment.descripcion,
      categoria: payment.categoria,
      responsable: payment.responsable,
      monto: payment.monto.toString(),
      vencimiento: payment.vencimiento,
      diaRecordatorio: payment.diaRecordatorio,
      medioPago: payment.medioPago,
      estado: payment.estado,
      tagsInput: payment.tags.join(', '),
    });
    setIsModalOpen(true);
  };

  const handleDelete = (id) => {
    if (confirm('¿Estás seguro de que deseas eliminar este servicio del control de pagos?')) {
      setPayments(payments.filter(p => p.id !== id));
    }
  };

  const handleToggleEstado = (id) => {
    setPayments(payments.map(p => {
      if (p.id === id) {
        const nuevoEstado = p.estado === 'PAGADO' ? 'PENDIENTE' : 'PAGADO';
        return {
          ...p,
          estado: nuevoEstado,
          fechaPago: nuevoEstado === 'PAGADO' ? HOY.toISOString().split('T')[0] : null
        };
      }
      return p;
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!formData.servicio || !formData.monto || !formData.vencimiento || !formData.responsable) {
      alert('Por favor complete todos los campos requeridos (*).');
      return;
    }

    const tagsArray = formData.tagsInput
      ? formData.tagsInput.split(',').map(tag => tag.trim()).filter(tag => tag !== '')
      : [];

    const nuevoPago = {
      id: editingPayment ? editingPayment.id : Date.now().toString(),
      servicio: formData.servicio,
      descripcion: formData.descripcion,
      categoria: formData.categoria,
      responsable: formData.responsable,
      monto: parseFloat(formData.monto),
      vencimiento: formData.vencimiento,
      diaRecordatorio: parseInt(formData.diaRecordatorio),
      medioPago: formData.medioPago,
      estado: formData.estado,
      fechaPago: formData.estado === 'PAGADO' ? (editingPayment?.fechaPago || HOY.toISOString().split('T')[0]) : null,
      tags: tagsArray
    };

    if (editingPayment) {
      setPayments(payments.map(p => p.id === editingPayment.id ? nuevoPago : p));
    } else {
      setPayments([...payments, nuevoPago]);
    }

    setIsModalOpen(false);
  };

  // Renderizador de etiquetas de alerta basadas en el estado y los días restantes
  const renderAlerta = (payment) => {
    if (payment.estado === 'PAGADO') {
      return (
        <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800 border border-emerald-200">
          <Check className="w-3 h-3 mr-1" />
          Pagó el: {formatearFecha(payment.fechaPago)}
        </span>
      );
    }

    const dias = obtenerDiasRestantes(payment.vencimiento);
    if (dias < 0) {
      return (
        <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-100 text-rose-800 border border-rose-200 animate-pulse">
          <AlertTriangle className="w-3 h-3 mr-1" />
          Vencido hace {-dias} {Math.abs(dias) === 1 ? 'día' : 'días'}
        </span>
      );
    } else if (dias === 0) {
      return (
        <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-100 text-amber-800 border border-amber-300">
          Vence hoy
        </span>
      );
    } else if (dias <= 5) {
      return (
        <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200">
          Vence en {dias} días
        </span>
      );
    } else {
      return (
        <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium bg-blue-50 text-blue-600 border border-blue-100">
          Faltan {dias} días
        </span>
      );
    }
  };

  // Datos para gráficos simples de distribución
  const gastosPorCategoria = useMemo(() => {
    const data = {};
    payments.forEach(p => {
      data[p.categoria] = (data[p.categoria] || 0) + p.monto;
    });
    return Object.entries(data).map(([name, val]) => ({ name, value: val }));
  }, [payments]);

  const totalCategoriasMonto = gastosPorCategoria.reduce((sum, item) => sum + item.value, 0);

  return (
    <div className="min-h-screen bg-slate-50 text-slate-800 font-sans">
      {/* HEADER PRINCIPAL */}
      <header className="sticky top-0 z-10 bg-white border-b border-slate-200 px-6 py-4 shadow-sm">
        <div className="max-w-7xl mx-auto flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <div className="flex items-center gap-2">
              <span className="px-2.5 py-1 text-xs font-bold bg-indigo-600 text-white rounded-md uppercase tracking-wider">PRO 2026</span>
              <h1 className="text-2xl font-bold tracking-tight text-slate-900">Control de Pagos y Servicios</h1>
            </div>
            <p className="text-sm text-slate-500 mt-1">
              Monitoreo y administración inteligente de gastos familiares y del negocio. Hoy es <span className="font-semibold text-indigo-600">{formatearFecha(HOY.toISOString().split('T')[0])}</span>.
            </p>
          </div>
          
          <button
            onClick={handleOpenAdd}
            className="inline-flex items-center justify-center px-4 py-2.5 bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold rounded-lg shadow-sm transition-colors gap-2 self-start md:self-auto"
          >
            <Plus className="w-4 h-4" />
            Nuevo Servicio
          </button>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 py-8 space-y-8">
        
        {/* RESUMEN DE TARJETAS / KPI */}
        <section className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          {/* Tarjeta 1: Total Presupuestado */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between text-slate-400">
                <span className="text-sm font-semibold uppercase tracking-wider">Monto Total</span>
                <div className="p-2 bg-slate-100 rounded-lg text-slate-700">
                  <TrendingUp className="w-5 h-5" />
                </div>
              </div>
              <div className="mt-4">
                <span className="text-3xl font-extrabold text-slate-900">S/. {stats.total.toFixed(2)}</span>
                <p className="text-xs text-slate-500 mt-1">Presupuestado este mes</p>
              </div>
            </div>
            <div className="absolute top-0 right-0 w-24 h-24 -mr-6 -mt-6 rounded-full bg-slate-50 z-0 opacity-50" />
          </div>

          {/* Tarjeta 2: Total Pagado */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between text-emerald-500">
                <span className="text-sm font-semibold uppercase tracking-wider text-slate-400">Total Pagado</span>
                <div className="p-2 bg-emerald-50 rounded-lg text-emerald-600">
                  <CheckCircle2 className="w-5 h-5" />
                </div>
              </div>
              <div className="mt-4">
                <span className="text-3xl font-extrabold text-emerald-600">S/. {stats.pagado.toFixed(2)}</span>
                <p className="text-xs text-emerald-600 font-medium mt-1">
                  {stats.total > 0 ? `${((stats.pagado / stats.total) * 100).toFixed(0)}% completado` : '0%'}
                </p>
              </div>
            </div>
            <div className="absolute top-0 right-0 w-24 h-24 -mr-6 -mt-6 rounded-full bg-emerald-50 z-0 opacity-50" />
          </div>

          {/* Tarjeta 3: Pendientes de Pago */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between text-amber-500">
                <span className="text-sm font-semibold uppercase tracking-wider text-slate-400">Por Pagar</span>
                <div className="p-2 bg-amber-50 rounded-lg text-amber-600">
                  <Wallet className="w-5 h-5" />
                </div>
              </div>
              <div className="mt-4">
                <span className="text-3xl font-extrabold text-amber-600">S/. {stats.pendiente.toFixed(2)}</span>
                <p className="text-xs text-slate-500 mt-1">{stats.countPendientes} servicios pendientes</p>
              </div>
            </div>
            <div className="absolute top-0 right-0 w-24 h-24 -mr-6 -mt-6 rounded-full bg-amber-50 z-0 opacity-50" />
          </div>

          {/* Tarjeta 4: Próximos Vencimientos */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden flex flex-col justify-between">
            <div>
              <div className="flex items-center justify-between text-rose-500">
                <span className="text-sm font-semibold uppercase tracking-wider text-slate-400">Próximos Alertas</span>
                <div className="p-2 bg-rose-50 rounded-lg text-rose-600">
                  <AlertTriangle className="w-5 h-5 text-rose-500" />
                </div>
              </div>
              <div className="mt-4">
                <span className={`text-3xl font-extrabold ${stats.proximosAVencer > 0 ? 'text-rose-600' : 'text-slate-900'}`}>
                  {stats.proximosAVencer}
                </span>
                <p className="text-xs text-slate-500 mt-1">Vencen en los próx. 5 días</p>
              </div>
            </div>
            <div className="absolute top-0 right-0 w-24 h-24 -mr-6 -mt-6 rounded-full bg-rose-50 z-0 opacity-50" />
          </div>
        </section>

        {/* ÁREA DE VISUALIZACIÓN / MINIGRAFICOS */}
        <section className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          
          {/* Distribución por Categoría */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm col-span-2">
            <div className="flex items-center justify-between mb-4">
              <div className="flex items-center gap-2">
                <BarChart3 className="w-5 h-5 text-indigo-600" />
                <h3 className="font-bold text-slate-800">Gastos por Categoría</h3>
              </div>
              <span className="text-xs text-slate-400">Total categorizado</span>
            </div>
            
            <div className="space-y-4">
              {gastosPorCategoria.map((cat, idx) => {
                const porcentaje = totalCategoriasMonto > 0 ? (cat.value / totalCategoriasMonto) * 100 : 0;
                return (
                  <div key={idx} className="space-y-1">
                    <div className="flex justify-between text-sm">
                      <span className="font-medium text-slate-700">{cat.name}</span>
                      <span className="font-semibold text-slate-900">
                        S/. {cat.value.toFixed(2)} <span className="text-xs text-slate-400">({porcentaje.toFixed(0)}%)</span>
                      </span>
                    </div>
                    <div className="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden">
                      <div 
                        className={`h-full rounded-full ${
                          cat.name === 'Personal' ? 'bg-blue-500' :
                          cat.name === 'Servicios básicos' ? 'bg-teal-500' :
                          cat.name === 'Negocio' ? 'bg-purple-500' :
                          cat.name === 'Educación' ? 'bg-indigo-500' : 'bg-slate-500'
                        }`}
                        style={{ width: `${porcentaje}%` }}
                      />
                    </div>
                  </div>
                );
              })}
            </div>
          </div>

          {/* Leyenda y Consejos de Ahorro con Tags */}
          <div className="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm flex flex-col justify-between">
            <div>
              <div className="flex items-center gap-2 mb-4">
                <Tag className="w-5 h-5 text-indigo-600" />
                <h3 className="font-bold text-slate-800">Uso de Etiquetas</h3>
              </div>
              <p className="text-xs text-slate-500 mb-4 leading-relaxed">
                Asigna etiquetas para segmentar los gastos detalladamente. Úsalas para filtrar rápidamente en el buscador.
              </p>
              
              <div className="flex flex-wrap gap-2">
                {Array.from(new Set(payments.flatMap(p => p.tags))).map((tag, idx) => (
                  <span 
                    key={idx} 
                    onClick={() => setSearchTerm(tag)}
                    className="cursor-pointer text-xs font-semibold px-2.5 py-1 bg-slate-100 text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 border border-slate-200 rounded-md transition-colors"
                  >
                    #{tag}
                  </span>
                ))}
              </div>
            </div>

            <div className="bg-indigo-50 border border-indigo-100 p-4 rounded-xl mt-6">
              <div className="flex items-start gap-2.5">
                <Info className="w-5 h-5 text-indigo-600 flex-shrink-0 mt-0.5" />
                <div>
                  <h4 className="text-xs font-bold text-indigo-900 uppercase">Recordatorio</h4>
                  <p className="text-xs text-indigo-700 leading-normal mt-1">
                    Próximo corte masivo de servicios básicos el día 10. ¡Monitorea los pendientes con regularidad!
                  </p>
                </div>
              </div>
            </div>
          </div>
        </section>

        {/* BARRA DE FILTROS Y BÚSQUEDA */}
        <section className="bg-white p-4 rounded-xl border border-slate-200 shadow-sm space-y-3">
          <div className="flex flex-col md:flex-row gap-3">
            {/* Buscador */}
            <div className="relative flex-1">
              <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400" />
              <input
                type="text"
                value={searchTerm}
                onChange={(e) => setSearchTerm(e.target.value)}
                placeholder="Buscar servicio, descripción o etiquetas (ej: #Casa)..."
                className="w-full pl-9 pr-4 py-2 border border-slate-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
              />
              {searchTerm && (
                <button 
                  onClick={() => setSearchTerm('')}
                  className="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600"
                >
                  <X className="w-4 h-4" />
                </button>
              )}
            </div>

            {/* Selector Categoría */}
            <div className="relative w-full md:w-48">
              <select
                value={filterCategoria}
                onChange={(e) => setFilterCategoria(e.target.value)}
                className="w-full appearance-none bg-white border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 pr-8"
              >
                <option value="Todas">Todas Categorías</option>
                {categoriasUnicas.filter(c => c !== 'Todas').map((cat, i) => (
                  <option key={i} value={cat}>{cat}</option>
                ))}
              </select>
              <ChevronDown className="absolute right-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400 pointer-events-none" />
            </div>

            {/* Selector Responsable */}
            <div className="relative w-full md:w-44">
              <select
                value={filterResponsable}
                onChange={(e) => setFilterResponsable(e.target.value)}
                className="w-full appearance-none bg-white border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 pr-8"
              >
                <option value="Todos">Responsables: Todos</option>
                {responsablesUnicos.filter(r => r !== 'Todos').map((resp, i) => (
                  <option key={i} value={resp}>{resp}</option>
                ))}
              </select>
              <ChevronDown className="absolute right-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400 pointer-events-none" />
            </div>

            {/* Selector Estado */}
            <div className="relative w-full md:w-40">
              <select
                value={filterEstado}
                onChange={(e) => setFilterEstado(e.target.value)}
                className="w-full appearance-none bg-white border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 pr-8"
              >
                <option value="Todos">Todos Estados</option>
                <option value="PAGADO">PAGADO</option>
                <option value="PENDIENTE">PENDIENTE</option>
              </select>
              <ChevronDown className="absolute right-2.5 top-1/2 -translate-y-1/2 w-4 h-4 text-slate-400 pointer-events-none" />
            </div>
          </div>
        </section>

        {/* TABLA DE CONTROL DE PAGOS */}
        <section className="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="bg-slate-50 border-b border-slate-200 text-xs font-bold text-slate-500 uppercase tracking-wider">
                  <th className="px-6 py-4">Servicio</th>
                  <th className="px-6 py-4">Categoría</th>
                  <th className="px-6 py-4">Responsable</th>
                  <th className="px-6 py-4 text-right">Monto</th>
                  <th className="px-6 py-4">Vencimiento</th>
                  <th className="px-6 py-4 text-center">Día Recordatorio</th>
                  <th className="px-6 py-4">Medio Pago</th>
                  <th className="px-6 py-4 text-center">Estado</th>
                  <th className="px-6 py-4">Alertas / Días</th>
                  <th className="px-6 py-4 text-center">Acciones</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100 text-sm">
                {filteredPayments.length > 0 ? (
                  filteredPayments.map((p) => (
                    <tr 
                      key={p.id} 
                      className={`hover:bg-slate-50/70 transition-colors ${p.estado === 'PAGADO' ? 'bg-slate-50/20' : ''}`}
                    >
                      {/* Servicio y Detalle */}
                      <td className="px-6 py-4 max-w-xs">
                        <div className="flex flex-col">
                          <span className="font-bold text-slate-800 flex items-center gap-2">
                            {p.servicio}
                          </span>
                          <span className="text-xs text-slate-400 font-light mt-0.5 line-clamp-2">
                            {p.descripcion}
                          </span>
                          {/* Tags - Preferencia de Usuario */}
                          <div className="flex flex-wrap gap-1 mt-1.5">
                            {p.tags.map((tag, i) => (
                              <span key={i} className="inline-flex items-center text-[10px] bg-slate-100 hover:bg-slate-200 text-slate-500 font-semibold px-1.5 py-0.5 rounded border border-slate-200 transition-colors">
                                #{tag}
                              </span>
                            ))}
                          </div>
                        </div>
                      </td>

                      {/* Categoría */}
                      <td className="px-6 py-4 whitespace-nowrap">
                        <span className={`inline-flex px-2.5 py-1 text-xs font-bold rounded-lg border ${CATEGORIAS_COLORES[p.categoria] || CATEGORIAS_COLORES['Otros']}`}>
                          {p.categoria}
                        </span>
                      </td>

                      {/* Responsable */}
                      <td className="px-6 py-4 whitespace-nowrap">
                        <div className="flex items-center gap-1.5 text-slate-700 font-medium">
                          <User className="w-3.5 h-3.5 text-slate-400" />
                          {p.responsable}
                        </div>
                      </td>

                      {/* Monto */}
                      <td className="px-6 py-4 text-right whitespace-nowrap font-bold text-slate-900">
                        S/. {p.monto.toFixed(2)}
                      </td>

                      {/* Vencimiento */}
                      <td className="px-6 py-4 whitespace-nowrap">
                        <div className="flex flex-col">
                          <span className="text-slate-800 font-semibold">{formatearFecha(p.vencimiento)}</span>
                          <span className="text-[10px] text-slate-400 font-mono mt-0.5">{p.vencimiento}</span>
                        </div>
                      </td>

                      {/* Día Recordatorio */}
                      <td className="px-6 py-4 text-center whitespace-nowrap text-slate-500 font-medium">
                        Día {p.diaRecordatorio}
                      </td>

                      {/* Medio de Pago */}
                      <td className="px-6 py-4 whitespace-nowrap">
                        <span className="inline-flex items-center px-2 py-0.5 border border-slate-300 rounded-lg text-xs font-semibold bg-white text-slate-600 shadow-sm">
                          {p.medioPago}
                        </span>
                      </td>

                      {/* Estado */}
                      <td className="px-6 py-4 text-center whitespace-nowrap">
                        <button
                          onClick={() => handleToggleEstado(p.id)}
                          title="Click para cambiar estado"
                          className={`inline-flex items-center px-3 py-1 rounded-full text-xs font-bold shadow-sm transition-transform active:scale-95 border ${
                            p.estado === 'PAGADO'
                              ? 'bg-emerald-500 text-white border-emerald-600 hover:bg-emerald-600'
                              : 'bg-amber-500 text-white border-amber-600 hover:bg-amber-600'
                          }`}
                        >
                          {p.estado === 'PAGADO' ? 'PAGADO' : 'PENDIENTE'}
                        </button>
                      </td>

                      {/* Alertas / Días */}
                      <td className="px-6 py-4 whitespace-nowrap">
                        {renderAlerta(p)}
                      </td>

                      {/* Acciones */}
                      <td className="px-6 py-4 text-center whitespace-nowrap">
                        <div className="flex items-center justify-center gap-1.5">
                          <button
                            onClick={() => handleOpenEdit(p)}
                            className="p-1.5 hover:bg-slate-100 text-slate-400 hover:text-indigo-600 rounded-lg transition-colors"
                            title="Editar Servicio"
                          >
                            <Edit3 className="w-4 h-4" />
                          </button>
                          <button
                            onClick={() => handleDelete(p.id)}
                            className="p-1.5 hover:bg-slate-100 text-slate-400 hover:text-rose-600 rounded-lg transition-colors"
                            title="Eliminar Servicio"
                          >
                            <Trash2 className="w-4 h-4" />
                          </button>
                        </div>
                      </td>
                    </tr>
                  ))
                ) : (
                  <tr>
                    <td colSpan="10" className="px-6 py-12 text-center text-slate-400 font-medium">
                      <Layers className="w-10 h-10 mx-auto text-slate-300 mb-2" />
                      No se encontraron servicios que coincidan con los filtros aplicados.
                    </td>
                  </tr>
                )}
              </tbody>
            </table>
          </div>
          <div className="bg-slate-50 px-6 py-4 border-t border-slate-200 flex justify-between items-center text-xs text-slate-500">
            <span>Mostrando {filteredPayments.length} de {payments.length} servicios registrados.</span>
            <span>Unidad Monetaria: Sol Peruano (S/.)</span>
          </div>
        </section>
      </main>

      {/* MODAL PARA AGREGAR / EDITAR SERVICIO */}
      {isModalOpen && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/50 backdrop-blur-sm p-4 overflow-y-auto">
          <div className="bg-white rounded-2xl shadow-xl w-full max-w-lg overflow-hidden border border-slate-100 transition-all">
            {/* Header Modal */}
            <div className="px-6 py-4 bg-slate-50 border-b border-slate-150 flex justify-between items-center">
              <h3 className="font-bold text-slate-800 text-lg flex items-center gap-2">
                {editingPayment ? <Edit3 className="w-5 h-5 text-indigo-600" /> : <Plus className="w-5 h-5 text-indigo-600" />}
                {editingPayment ? 'Editar Control de Servicio' : 'Nuevo Control de Servicio'}
              </h3>
              <button 
                onClick={() => setIsModalOpen(false)}
                className="p-1 text-slate-400 hover:text-slate-600 rounded-lg hover:bg-slate-200 transition-colors"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            {/* Formulario */}
            <form onSubmit={handleSubmit} className="p-6 space-y-4">
              {/* Servicio */}
              <div>
                <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Nombre del Servicio *</label>
                <input
                  type="text"
                  required
                  placeholder="Ej: Luz casa, Internet, Universidad..."
                  value={formData.servicio}
                  onChange={(e) => setFormData({...formData, servicio: e.target.value})}
                  className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                />
              </div>

              {/* Descripción */}
              <div>
                <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Descripción corta</label>
                <input
                  type="text"
                  placeholder="Ej: Recibo Enel del mes, sub-recibo comercial, etc."
                  value={formData.descripcion}
                  onChange={(e) => setFormData({...formData, descripcion: e.target.value})}
                  className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                />
              </div>

              {/* Categoría y Responsable */}
              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Categoría</label>
                  <select
                    value={formData.categoria}
                    onChange={(e) => setFormData({...formData, categoria: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  >
                    <option value="Personal">Personal</option>
                    <option value="Servicios básicos">Servicios básicos</option>
                    <option value="Negocio">Negocio</option>
                    <option value="Educación">Educación</option>
                    <option value="Otros">Otros</option>
                  </select>
                </div>
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Responsable *</label>
                  <input
                    type="text"
                    required
                    placeholder="Ej: Rodrigo, Mamá, Papá..."
                    value={formData.responsable}
                    onChange={(e) => setFormData({...formData, responsable: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  />
                </div>
              </div>

              {/* Monto y Vencimiento */}
              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Monto (S/.) *</label>
                  <input
                    type="number"
                    step="0.01"
                    required
                    min="0"
                    placeholder="0.00"
                    value={formData.monto}
                    onChange={(e) => setFormData({...formData, monto: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  />
                </div>
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Vencimiento *</label>
                  <input
                    type="date"
                    required
                    value={formData.vencimiento}
                    onChange={(e) => setFormData({...formData, vencimiento: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  />
                </div>
              </div>

              {/* Recordatorio, Medio Pago y Estado */}
              <div className="grid grid-cols-3 gap-3">
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Día Recordatorio</label>
                  <input
                    type="number"
                    min="1"
                    max="31"
                    value={formData.diaRecordatorio}
                    onChange={(e) => setFormData({...formData, diaRecordatorio: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  />
                </div>
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Medio Pago</label>
                  <select
                    value={formData.medioPago}
                    onChange={(e) => setFormData({...formData, medioPago: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  >
                    {MEDIOS_PAGO.map((mp, i) => (
                      <option key={i} value={mp}>{mp}</option>
                    ))}
                  </select>
                </div>
                <div>
                  <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Estado</label>
                  <select
                    value={formData.estado}
                    onChange={(e) => setFormData({...formData, estado: e.target.value})}
                    className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                  >
                    <option value="PENDIENTE">PENDIENTE</option>
                    <option value="PAGADO">PAGADO</option>
                  </select>
                </div>
              </div>

              {/* Tags / Etiquetas (Preferencia de usuario) */}
              <div>
                <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1 flex items-center justify-between">
                  <span>Etiquetas (Separadas por comas)</span>
                  <span className="text-[10px] text-indigo-500">Siempre agrega tags</span>
                </label>
                <input
                  type="text"
                  placeholder="Ej: Casa, Mensual, Importante"
                  value={formData.tagsInput}
                  onChange={(e) => setFormData({...formData, tagsInput: e.target.value})}
                  className="w-full border border-slate-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
                />
                <p className="text-[10px] text-slate-400 mt-1">Usa estas etiquetas para facilitar filtros cruzados en tu panel.</p>
              </div>

              {/* Botones de acción del Modal */}
              <div className="pt-4 border-t border-slate-100 flex items-center justify-end gap-3">
                <button
                  type="button"
                  onClick={() => setIsModalOpen(false)}
                  className="px-4 py-2 border border-slate-200 rounded-lg text-sm font-semibold text-slate-600 hover:bg-slate-50 transition-colors"
                >
                  Cancelar
                </button>
                <button
                  type="submit"
                  className="px-4 py-2 bg-indigo-600 hover:bg-indigo-700 text-white rounded-lg text-sm font-semibold transition-colors shadow-sm"
                >
                  {editingPayment ? 'Guardar Cambios' : 'Agregar Servicio'}
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
}
