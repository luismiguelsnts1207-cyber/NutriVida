import React, { useMemo, useState, useEffect } from "react";
import { motion } from "framer-motion";
import { Apple, Salad, Moon, SunMedium, Calculator, Download, Utensils, HeartPulse, Search } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle, CardDescription } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";

// --- Helpers ---
const clamp = (n, min, max) => Math.min(Math.max(n, min), max);

const Section = ({ id, title, icon: Icon, children, description }) => (
  <section id={id} className="py-14 sm:py-20">
    <div className="max-w-6xl mx-auto px-4">
      <div className="flex items-center gap-3 mb-6">
        {Icon && <Icon className="w-6 h-6" />}
        <h2 className="text-2xl sm:text-3xl font-bold tracking-tight">{title}</h2>
      </div>
      {description && (
        <p className="text-muted-foreground mb-6 max-w-3xl">{description}</p>
      )}
      {children}
    </div>
  </section>
);

const recipesSeed = [
  {
    title: "Bowl Proteico de Quinoa",
    kcal: 520,
    macros: { p: 35, c: 62, g: 14 },
    tags: ["almoço", "sem glúten"],
  },
  {
    title: "Omelete de Espinafre e Ricota",
    kcal: 340,
    macros: { p: 28, c: 6, g: 22 },
    tags: ["café da manhã", "low-carb"],
  },
  {
    title: "Iogurte Grego com Frutas & Granola",
    kcal: 410,
    macros: { p: 23, c: 55, g: 12 },
    tags: ["lanche", "rápido"],
  },
  {
    title: "Tilápia Assada com Legumes",
    kcal: 460,
    macros: { p: 38, c: 35, g: 18 },
    tags: ["jantar", "leve"],
  },
];

function useDarkMode() {
  const [dark, setDark] = useState(false);
  useEffect(() => {
    if (dark) document.documentElement.classList.add("dark");
    else document.documentElement.classList.remove("dark");
  }, [dark]);
  return [dark, setDark];
}

export default function NutriVida() {
  const [dark, setDark] = useDarkMode();

  // BMI calculator
  const [height, setHeight] = useState(170); // cm
  const [weight, setWeight] = useState(70); // kg
  const bmi = useMemo(() => (height > 0 ? weight / (height / 100) ** 2 : 0), [height, weight]);
  const bmiCat = useMemo(() => {
    if (!bmi) return "";
    if (bmi < 18.5) return "Abaixo do peso";
    if (bmi < 25) return "Peso normal";
    if (bmi < 30) return "Sobrepeso";
    return "Obesidade";
  }, [bmi]);

  // Macro calculator
  const [age, setAge] = useState(28);
  const [sex, setSex] = useState("m");
  const [activity, setActivity] = useState(1.55); // Moderado
  const [goal, setGoal] = useState("manter");

  const bmr = useMemo(() => {
    // Mifflin-St Jeor
    const s = sex === "m" ? 5 : -161;
    return Math.round(10 * weight + 6.25 * height - 5 * age + s);
  }, [weight, height, age, sex]);

  const tdee = useMemo(() => Math.round(bmr * Number(activity)), [bmr, activity]);
  const targetCalories = useMemo(() => {
    if (goal === "perder") return Math.round(tdee * 0.8);
    if (goal === "ganhar") return Math.round(tdee * 1.1);
    return tdee; // manter
  }, [tdee, goal]);

  const macros = useMemo(() => {
    // Distribuição padrão: 30% proteína, 45% carbo, 25% gordura
    const pCal = targetCalories * 0.3;
    const cCal = targetCalories * 0.45;
    const gCal = targetCalories * 0.25;
    return {
      protein: Math.round(pCal / 4),
      carbs: Math.round(cCal / 4),
      fat: Math.round(gCal / 9),
    };
  }, [targetCalories]);

  // Meal planner (simple local state)
  const [planner, setPlanner] = useState(() => ({
    Segunda: { Café: "Iogurte + frutas", Almoço: "Frango + arroz + salada", Jantar: "Sopa de legumes" },
    Terça: { Café: "Ovos mexidos + pão integral", Almoço: "Peixe + batata + brócolis", Jantar: "Sanduíche natural" },
    Quarta: { Café: "Vitamina de banana", Almoço: "Carne magra + quinoa", Jantar: "Panqueca de aveia" },
    Quinta: { Café: "Crepioca + queijo", Almoço: "Frango desfiado + legumes", Jantar: "Salada completa" },
    Sexta: { Café: "Aveia + maçã + canela", Almoço: "Tilápia + arroz integral", Jantar: "Wrap de frango" },
    Sábado: { Café: "Tapioca + ovo", Almoço: "Feijão + arroz + bife", Jantar: "Lasanha de abobrinha" },
    Domingo: { Café: "Pão integral + cottage", Almoço: "Frango ao forno + legumes", Jantar: "Sopa de lentilha" },
  }));

  const downloadPlannerCSV = () => {
    const headers = ["Dia", "Café", "Almoço", "Jantar"];
    const rows = Object.entries(planner).map(([dia, refeicoes]) => [dia, refeicoes.Café, refeicoes.Almoço, refeicoes.Jantar]);
    const csv = [headers.join(","), ...rows.map(r => r.map(v => `"${(v || "").replaceAll('"', '""')}"`).join(","))].join("\n");
    const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "planejador_refeicoes.csv";
    a.click();
    URL.revokeObjectURL(url);
  };

  const RecipeCard = ({ r }) => (
    <Card className="rounded-2xl">
      <CardHeader>
        <CardTitle className="text-lg">{r.title}</CardTitle>
        <CardDescription>{r.tags.join(" • ")}</CardDescription>
      </CardHeader>
      <CardContent className="flex items-center justify-between">
        <div className="text-sm">
          <div className="font-medium">{r.kcal} kcal</div>
          <div className="text-muted-foreground">P {r.macros.p}g • C {r.macros.c}g • G {r.macros.g}g</div>
        </div>
        <Button variant="secondary" className="rounded-2xl">Ver receita</Button>
      </CardContent>
    </Card>
  );

  return (
    <div className="min-h-screen bg-background text-foreground">
      {/* Header */}
      <header className="sticky top-0 z-50 border-b bg-background/70 backdrop-blur">
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between gap-4">
          <div className="flex items-center gap-2 font-bold">
            <Apple className="w-5 h-5" />
            <span>NutriVida</span>
          </div>
          <nav className="hidden sm:flex items-center gap-4 text-sm">
            <a href="#calculadoras" className="hover:underline">Calculadoras</a>
            <a href="#receitas" className="hover:underline">Receitas</a>
            <a href="#planejador" className="hover:underline">Planejador</a>
            <a href="#dicas" className="hover:underline">Dicas</a>
          </nav>
          <div className="flex items-center gap-2">
            <Button variant="ghost" size="icon" aria-label="Alternar tema" onClick={() => setDark(v => !v)} className="rounded-full" >
              {dark ? <SunMedium className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
            </Button>
            <a href="#calculadoras"><Button className="rounded-2xl" size="sm">Começar</Button></a>
          </div>
        </div>
      </header>

      {/* Hero */}
      <div className="relative overflow-hidden">
        <div className="absolute inset-0 -z-10 opacity-40 blur-3xl" aria-hidden>
          <div className="w-[50rem] h-[50rem] rounded-full bg-gradient-to-tr from-emerald-400 to-lime-300 absolute -top-40 -left-40" />
          <div className="w-[40rem] h-[40rem] rounded-full bg-gradient-to-tr from-teal-400 to-cyan-300 absolute -bottom-40 -right-40" />
        </div>
        <div className="max-w-6xl mx-auto px-4 py-16 sm:py-24">
          <motion.h1 initial={{opacity:0, y: 10}} animate={{opacity:1,y:0}} transition={{duration:.6}} className="text-3xl sm:text-5xl font-extrabold tracking-tight">
            Seu guia simples de <span className="underline decoration-wavy decoration-lime-400 underline-offset-8">nutrição inteligente</span>
          </motion.h1>
          <p className="mt-4 max-w-2xl text-muted-foreground">
            Calcule suas metas, planeje refeições e descubra receitas práticas — tudo em um só lugar.
          </p>
          <div className="mt-6 flex gap-3">
            <a href="#calculadoras"><Button size="lg" className="rounded-2xl"><Calculator className="w-4 h-4 mr-2"/>Calcular metas</Button></a>
            <a href="#receitas"><Button variant="secondary" size="lg" className="rounded-2xl"><Utensils className="w-4 h-4 mr-2"/>Explorar receitas</Button></a>
          </div>
        </div>
      </div>

      {/* Calculators */}
      <Section id="calculadoras" title="Calculadoras" icon={Calculator} description="Estimativas simples com base em fórmulas populares. Procure orientação profissional para avaliação individualizada.">
        <Tabs defaultValue="bmi" className="">
          <TabsList className="grid grid-cols-2 sm:w-auto">
            <TabsTrigger value="bmi">IMC</TabsTrigger>
            <TabsTrigger value="macros">Calorias & Macros</TabsTrigger>
          </TabsList>
          <TabsContent value="bmi" className="mt-6">
            <Card className="rounded-2xl">
              <CardContent className="p-6 grid sm:grid-cols-3 gap-4">
                <div>
                  <Label htmlFor="altura">Altura (cm)</Label>
                  <Input id="altura" type="number" min={120} max={230} value={height} onChange={(e)=> setHeight(clamp(Number(e.target.value), 100, 260))} />
                </div>
                <div>
                  <Label htmlFor="peso">Peso (kg)</Label>
                  <Input id="peso" type="number" min={30} max={250} value={weight} onChange={(e)=> setWeight(clamp(Number(e.target.value), 20, 350))} />
                </div>
                <div className="flex flex-col justify-end">
                  <div className="text-sm text-muted-foreground">Resultado</div>
                  <div className="text-3xl font-bold leading-tight">{bmi ? bmi.toFixed(1) : "—"}</div>
                  <div className="text-sm">{bmiCat}</div>
                </div>
              </CardContent>
            </Card>
          </TabsContent>
          <TabsContent value="macros" className="mt-6">
            <Card className="rounded-2xl">
              <CardContent className="p-6 grid gap-4">
                <div className="grid sm:grid-cols-4 gap-4">
                  <div>
                    <Label>Idade</Label>
                    <Input type="number" min={12} max={100} value={age} onChange={(e)=> setAge(clamp(Number(e.target.value), 12, 100))} />
                  </div>
                  <div>
                    <Label>Sexo</Label>
                    <Select value={sex} onValueChange={setSex}>
                      <SelectTrigger><SelectValue placeholder="Selecione" /></SelectTrigger>
                      <SelectContent>
                        <SelectItem value="m">Masculino</SelectItem>
                        <SelectItem value="f">Feminino</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>
                  <div>
                    <Label>Nível de atividade</Label>
                    <Select value={String(activity)} onValueChange={(v)=> setActivity(Number(v))}>
                      <SelectTrigger><SelectValue placeholder="Selecione" /></SelectTrigger>
                      <SelectContent>
                        <SelectItem value="1.2">Sedentário</SelectItem>
                        <SelectItem value="1.375">Leve</SelectItem>
                        <SelectItem value="1.55">Moderado</SelectItem>
                        <SelectItem value="1.725">Intenso</SelectItem>
                        <SelectItem value="1.9">Muito intenso</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>
                  <div>
                    <Label>Objetivo</Label>
                    <Select value={goal} onValueChange={setGoal}>
                      <SelectTrigger><SelectValue placeholder="Selecione" /></SelectTrigger>
                      <SelectContent>
                        <SelectItem value="perder">Perder peso</SelectItem>
                        <SelectItem value="manter">Manter</SelectItem>
                        <SelectItem value="ganhar">Ganhar massa</SelectItem>
                      </SelectContent>
                    </Select>
                  </div>
                </div>
                <div className="grid sm:grid-cols-4 gap-4">
                  <Card className="rounded-xl"><CardContent className="p-4"><div className="text-xs text-muted-foreground">BMR</div><div className="text-2xl font-bold">{bmr}</div></CardContent></Card>
                  <Card className="rounded-xl"><CardContent className="p-4"><div className="text-xs text-muted-foreground">TDEE</div><div className="text-2xl font-bold">{tdee}</div></CardContent></Card>
                  <Card className="rounded-xl"><CardContent className="p-4"><div className="text-xs text-muted-foreground">Calorias alvo</div><div className="text-2xl font-bold">{targetCalories}</div></CardContent></Card>
                  <Card className="rounded-xl"><CardContent className="p-4"><div className="text-xs text-muted-foreground">Resumo macros</div><div className="text-sm">P {macros.protein}g • C {macros.carbs}g • G {macros.fat}g</div></CardContent></Card>
                </div>
              </CardContent>
            </Card>
          </TabsContent>
        </Tabs>
      </Section>

      {/* Recipes */}
      <Section id="receitas" title="Receitas" icon={Salad} description="Sugestões rápidas para inspirar seu cardápio. Ajuste por preferência e necessidade.">
        <div className="flex items-center gap-2 mb-4">
          <div className="relative w-full max-w-xs">
            <Search className="w-4 h-4 absolute left-3 top-1/2 -translate-y-1/2" />
            <Input placeholder="Buscar por nome ou tag…" className="pl-9" onChange={(e)=>{
              const q = e.target.value.toLowerCase();
              const filtered = recipesSeed.filter(r => r.title.toLowerCase().includes(q) || r.tags.some(t => t.includes(q)));
              setList(filtered);
            }} />
          </div>
        </div>
        <RecipeGrid />
      </Section>

      {/* Planner */}
      <Section id="planejador" title="Planejador semanal" icon={Download} description="Edite os campos diretamente e baixe seu plano em CSV.">
        <div className="overflow-x-auto">
          <table className="min-w-full text-sm border rounded-2xl overflow-hidden">
            <thead>
              <tr className="bg-muted">
                <th className="text-left p-3">Dia</th>
                <th className="text-left p-3">Café</th>
                <th className="text-left p-3">Almoço</th>
                <th className="text-left p-3">Jantar</th>
              </tr>
            </thead>
            <tbody>
              {Object.entries(planner).map(([dia, refeicoes]) => (
                <tr key={dia} className="border-t">
                  <td className="p-3 font-medium">{dia}</td>
                  {(["Café","Almoço","Jantar"]).map((ref) => (
                    <td key={ref} className="p-0">
                      <Input
                        className="rounded-none border-0 focus-visible:ring-0 p-3"
                        defaultValue={refeicoes[ref]}
                        onBlur={(e)=> setPlanner(p => ({...p, [dia]: {...p[dia], [ref]: e.target.value}}))}
                      />
                    </td>
                  ))}
                </tr>
              ))}
            </tbody>
          </table>
        </div>
        <div className="mt-4">
          <Button className="rounded-2xl" onClick={downloadPlannerCSV}><Download className="w-4 h-4 mr-2"/>Baixar CSV</Button>
        </div>
      </Section>

      {/* Tips */}
      <Section id="dicas" title="Hábitos que importam" icon={HeartPulse} description="Pequenas mudanças consistentes geram grandes resultados.">
        <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
          {[
            {title: "Proteína em cada refeição", desc: "Inclua uma fonte magra para saciedade e manutenção muscular."},
            {title: "Fibras diárias", desc: "Frutas, verduras, legumes e grãos integrais ajudam a saúde intestinal."},
            {title: "Água ao alcance", desc: "Carregue uma garrafa e beba ao longo do dia."},
            {title: "Sono de qualidade", desc: "7–9h por noite para regular apetite e energia."},
            {title: "Movimente-se", desc: "Caminhadas e treino de força potencializam resultados."},
            {title: "Planeje o básico", desc: "Tenha opções práticas para evitar improvisos calóricos."},
          ].map((t) => (
            <Card key={t.title} className="rounded-2xl">
              <CardHeader><CardTitle className="text-lg">{t.title}</CardTitle></CardHeader>
              <CardContent className="text-muted-foreground">{t.desc}</CardContent>
            </Card>
          ))}
        </div>
      </Section>

      {/* Footer */}
      <footer className="border-t py-10">
        <div className="max-w-6xl mx-auto px-4 text-sm text-muted-foreground flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div>© {new Date().getFullYear()} NutriVida. Conteúdo educacional, não substitui acompanhamento profissional.</div>
          <div className="flex gap-4">
            <a className="hover:underline" href="#calculadoras">Calculadoras</a>
            <a className="hover:underline" href="#receitas">Receitas</a>
            <a className="hover:underline" href="#planejador">Planejador</a>
          </div>
        </div>
      </footer>
    </div>
  );

  function RecipeGrid(){
    const [list, setList] = useState(recipesSeed);
    // expose setter upward (hacky but fine here)
    (window).setList = setList;
    return (
      <div className="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
        {list.map((r) => <RecipeCard key={r.title} r={r} />)}
      </div>
    );
  }
}
