import { useState } from "react";
import { Star, MapPin, Phone, Clock, Utensils, ShoppingBag, Truck, ChevronRight, Menu, X } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";

const NAV_LINKS = [
  { label: "Inicio", href: "#inicio" },
  { label: "Nosotros", href: "#nosotros" },
  { label: "Menú", href: "#menu" },
  { label: "Reseñas", href: "#resenas" },
  { label: "Ubicación", href: "#ubicacion" },
];

const MENU_ITEMS = [
  {
    name: "Enchiladas de Mole",
    description: "Tortillas rellenas bañadas en nuestro mole tradicional, preparado con más de 20 ingredientes selectos.",
    tag: "Popular",
    price: "$$",
  },
  {
    name: "Chile en Nogada",
    description: "Chile poblano relleno de picadillo, cubierto con salsa de nuez, granada y perejil. Un clásico de temporada.",
    tag: "Popular",
    price: "$$",
  },
  {
    name: "Postre de Cereza",
    description: "Delicioso postre artesanal de cereza, el cierre perfecto para una gran comida.",
    tag: "Recomendado",
    price: "$",
  },
  {
    name: "Menú del Día",
    description: "Menú que cambia diariamente según la disponibilidad de productos locales frescos. Pregunta por las opciones de hoy.",
    tag: "Especial",
    price: "$$",
  },
];

const REVIEWS = [
  {
    name: "Elena Busso",
    date: "Hace 2 años",
    rating: 5,
    text: "Tuvimos una cena increíble en La Tama, gracias a la sugerencia de un amigo. El restaurante ofrece comida tradicional de alta calidad en un ambiente acogedor. El menú cambia todos los días según la disponibilidad de productos locales, y la fórmula del \"menú del día\" permite degustar diferentes platos a un precio muy razonable. ¡Muy recomendable!",
    reviews: "7 reseñas",
  },
  {
    name: "Hanne Van Reusel",
    date: "Hace 6 años",
    rating: 5,
    text: "Un lugar muy auténtico, comida deliciosa y sobre todo un ambiente muy cálido y generoso.",
    reviews: "5 reseñas",
  },
  {
    name: "Luis Carmona Solís",
    date: "Hace 7 años",
    rating: 5,
    text: "¡Gran lugar y gran experiencia!",
    reviews: "10 reseñas · Guía Local",
  },
];

const SERVICES = [
  { icon: Utensils, title: "Comer en el lugar", desc: "Disfruta de nuestra comida en un ambiente acogedor y tradicional." },
  { icon: ShoppingBag, title: "Para llevar", desc: "Ordena y recoge tu comida lista para disfrutar donde quieras." },
  { icon: Truck, title: "Entrega a domicilio", desc: "Te llevamos nuestros platillos hasta la puerta de tu casa." },
];

const Stars = ({ count }: { count: number }) => (
  <div className="flex gap-0.5">
    {Array.from({ length: 5 }).map((_, i) => (
      <Star key={i} className={`h-4 w-4 ${i < count ? "fill-accent text-accent" : "text-muted"}`} />
    ))}
  </div>
);

const Index = () => {
  const [mobileOpen, setMobileOpen] = useState(false);

  return (
    <div className="min-h-screen bg-background font-['Inter',sans-serif]">
      {/* Navbar */}
      <nav className="fixed top-0 left-0 right-0 z-50 bg-background/90 backdrop-blur border-b">
        <div className="max-w-6xl mx-auto px-4 flex items-center justify-between h-14">
          <a href="#inicio" className="font-['Playfair_Display',serif] text-xl font-bold text-primary">La Tama</a>
          <div className="hidden md:flex gap-6">
            {NAV_LINKS.map((l) => (
              <a key={l.href} href={l.href} className="text-sm font-medium text-muted-foreground hover:text-primary transition-colors">{l.label}</a>
            ))}
          </div>
          <Button variant="ghost" size="icon" className="md:hidden" onClick={() => setMobileOpen(!mobileOpen)}>
            {mobileOpen ? <X /> : <Menu />}
          </Button>
        </div>
        {mobileOpen && (
          <div className="md:hidden border-t bg-background px-4 pb-4 flex flex-col gap-3">
            {NAV_LINKS.map((l) => (
              <a key={l.href} href={l.href} onClick={() => setMobileOpen(false)} className="text-sm font-medium text-muted-foreground hover:text-primary py-1">{l.label}</a>
            ))}
          </div>
        )}
      </nav>

      {/* Hero */}
      <section id="inicio" className="relative pt-14">
        <div className="bg-primary min-h-[70vh] flex items-center justify-center px-4">
          <div className="text-center max-w-2xl mx-auto py-20">
            <p className="text-primary-foreground/70 text-sm tracking-widest uppercase mb-4">Bar & Grill · Naucalpan de Juárez</p>
            <h1 className="font-['Playfair_Display',serif] text-4xl md:text-6xl font-bold text-primary-foreground mb-6">
              Restaurante La Tama
            </h1>
            <div className="flex items-center justify-center gap-2 mb-6">
              <Stars count={4} />
              <span className="text-primary-foreground/80 text-sm font-medium">4.4</span>
              <span className="text-primary-foreground/60 text-sm">(427 reseñas)</span>
            </div>
            <p className="text-primary-foreground/80 text-lg mb-8 leading-relaxed">
              Comida tradicional mexicana de alta calidad en un ambiente acogedor.
              Menú del día con productos locales frescos.
            </p>
            <div className="flex flex-col sm:flex-row gap-3 justify-center">
              <Button size="lg" className="bg-accent text-accent-foreground hover:bg-accent/90 font-semibold">
                <a href="#menu">Ver Menú</a>
              </Button>
              <Button size="lg" variant="outline" className="border-primary-foreground/30 text-primary-foreground hover:bg-primary-foreground/10">
                <a href="tel:5527453934">Llamar ahora</a>
              </Button>
            </div>
          </div>
        </div>
      </section>

      {/* Info bar */}
      <section className="bg-card border-b">
        <div className="max-w-6xl mx-auto px-4 py-4 flex flex-wrap gap-4 justify-center text-sm text-muted-foreground">
          <span className="flex items-center gap-1.5"><Clock className="h-4 w-4 text-accent" /> Abierto · Cierra 10 PM</span>
          <span className="flex items-center gap-1.5"><Phone className="h-4 w-4 text-accent" /> 55 2745 3934</span>
          <span className="flex items-center gap-1.5"><MapPin className="h-4 w-4 text-accent" /> Sta Cruz Acatlán, Naucalpan</span>
        </div>
      </section>

      {/* Sobre Nosotros */}
      <section id="nosotros" className="py-20 px-4">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="font-['Playfair_Display',serif] text-3xl md:text-4xl font-bold text-foreground mb-6">Sobre Nosotros</h2>
          <p className="text-muted-foreground text-lg leading-relaxed max-w-2xl mx-auto">
            En La Tama ofrecemos comida tradicional mexicana de alta calidad, preparada con productos locales frescos.
            Nuestro menú cambia todos los días según la disponibilidad, asegurando siempre los sabores más auténticos
            en un ambiente cálido y acogedor. Una experiencia gastronómica que te hará sentir como en casa.
          </p>
        </div>
      </section>

      {/* Servicios */}
      <section className="py-16 px-4 bg-card">
        <div className="max-w-5xl mx-auto">
          <h2 className="font-['Playfair_Display',serif] text-3xl font-bold text-center text-foreground mb-10">Nuestros Servicios</h2>
          <div className="grid md:grid-cols-3 gap-6">
            {SERVICES.map((s) => (
              <Card key={s.title} className="text-center border-border/50">
                <CardContent className="pt-8 pb-6 px-6">
                  <div className="mx-auto w-14 h-14 rounded-full bg-accent/15 flex items-center justify-center mb-4">
                    <s.icon className="h-7 w-7 text-accent" />
                  </div>
                  <h3 className="font-semibold text-foreground text-lg mb-2">{s.title}</h3>
                  <p className="text-muted-foreground text-sm">{s.desc}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Menú */}
      <section id="menu" className="py-20 px-4">
        <div className="max-w-5xl mx-auto">
          <h2 className="font-['Playfair_Display',serif] text-3xl md:text-4xl font-bold text-center text-foreground mb-4">Menú Destacado</h2>
          <p className="text-center text-muted-foreground mb-10">Nuestros platillos más populares</p>
          <div className="grid sm:grid-cols-2 gap-6">
            {MENU_ITEMS.map((item) => (
              <Card key={item.name} className="overflow-hidden border-border/50 hover:shadow-md transition-shadow">
                <div className="h-40 bg-muted flex items-center justify-center">
                  <Utensils className="h-12 w-12 text-muted-foreground/30" />
                </div>
                <CardContent className="p-5">
                  <div className="flex items-center gap-2 mb-2">
                    <span className="text-xs font-semibold bg-accent/15 text-accent px-2 py-0.5 rounded">{item.tag}</span>
                    <span className="text-xs text-muted-foreground ml-auto">{item.price}</span>
                  </div>
                  <h3 className="font-semibold text-foreground text-lg mb-1">{item.name}</h3>
                  <p className="text-muted-foreground text-sm leading-relaxed">{item.description}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Reseñas */}
      <section id="resenas" className="py-20 px-4 bg-card">
        <div className="max-w-5xl mx-auto">
          <h2 className="font-['Playfair_Display',serif] text-3xl md:text-4xl font-bold text-center text-foreground mb-2">Reseñas</h2>
          <div className="flex items-center justify-center gap-2 mb-10">
            <Stars count={4} />
            <span className="font-bold text-foreground text-lg">4.4</span>
            <span className="text-muted-foreground text-sm">(427 reseñas)</span>
          </div>
          <div className="grid md:grid-cols-3 gap-6">
            {REVIEWS.map((r) => (
              <Card key={r.name} className="border-border/50">
                <CardContent className="p-6">
                  <Stars count={r.rating} />
                  <p className="text-muted-foreground text-sm mt-4 mb-4 leading-relaxed line-clamp-5">"{r.text}"</p>
                  <div className="border-t pt-3">
                    <p className="font-semibold text-foreground text-sm">{r.name}</p>
                    <p className="text-muted-foreground text-xs">{r.reviews} · {r.date}</p>
                  </div>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* Horarios Populares */}
      <section className="py-16 px-4">
        <div className="max-w-4xl mx-auto">
          <h2 className="font-['Playfair_Display',serif] text-2xl font-bold text-center text-foreground mb-8">Horarios Populares</h2>
          <p className="text-center text-muted-foreground text-sm mb-6">Miércoles</p>
          <div className="flex items-end justify-center gap-1 h-32">
            {[15, 25, 40, 55, 80, 95, 100, 90, 70, 50, 35, 20, 10].map((h, i) => (
              <div key={i} className="flex flex-col items-center gap-1 flex-1 max-w-8">
                <div className="w-full bg-accent/30 rounded-t" style={{ height: `${h}%` }}>
                  <div className="w-full h-full bg-accent/60 rounded-t" style={{ height: `${Math.min(h + 10, 100)}%` }} />
                </div>
              </div>
            ))}
          </div>
          <div className="flex justify-between text-xs text-muted-foreground mt-2 px-1">
            <span>6a</span><span>9a</span><span>12p</span><span>3p</span><span>6p</span><span>9p</span>
          </div>
        </div>
      </section>

      {/* Ubicación y Contacto */}
      <section id="ubicacion" className="py-20 px-4 bg-card">
        <div className="max-w-5xl mx-auto">
          <h2 className="font-['Playfair_Display',serif] text-3xl md:text-4xl font-bold text-center text-foreground mb-10">Ubicación y Contacto</h2>
          <div className="grid md:grid-cols-2 gap-8">
            {/* Mapa */}
            <div className="rounded-lg overflow-hidden border h-64 md:h-auto min-h-[280px] bg-muted">
              <iframe
                title="Ubicación de La Tama"
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3762.2!2d-99.24!3d19.48!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTnCsDI4JzQ4LjAiTiA5OcKwMTQnMjQuMCJX!5e0!3m2!1ses!2smx!4v1"
                width="100%"
                height="100%"
                style={{ border: 0 }}
                allowFullScreen
                loading="lazy"
                referrerPolicy="no-referrer-when-downgrade"
              />
            </div>
            {/* Info + Form */}
            <div>
              <div className="mb-6 space-y-3">
                <p className="flex items-start gap-2 text-sm text-foreground">
                  <MapPin className="h-4 w-4 text-accent mt-0.5 shrink-0" />
                  De Las Mixtecas 5-B, Sta Cruz Acatlán, 53150 Naucalpan de Juárez, Méx.
                </p>
                <p className="flex items-center gap-2 text-sm text-foreground">
                  <Phone className="h-4 w-4 text-accent shrink-0" />
                  <a href="tel:5527453934" className="hover:text-primary transition-colors">55 2745 3934</a>
                </p>
                <p className="flex items-center gap-2 text-sm text-foreground">
                  <Clock className="h-4 w-4 text-accent shrink-0" />
                  Abierto · Cierra 10 PM
                </p>
              </div>
              <h3 className="font-semibold text-foreground mb-3">Envíanos un mensaje</h3>
              <form className="space-y-3" onSubmit={(e) => e.preventDefault()}>
                <Input placeholder="Tu nombre" className="bg-background" />
                <Input type="email" placeholder="Tu correo electrónico" className="bg-background" />
                <Textarea placeholder="Tu mensaje" rows={3} className="bg-background" />
                <Button className="w-full bg-accent text-accent-foreground hover:bg-accent/90">
                  Enviar mensaje <ChevronRight className="h-4 w-4" />
                </Button>
              </form>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-primary text-primary-foreground py-10 px-4">
        <div className="max-w-5xl mx-auto text-center">
          <h3 className="font-['Playfair_Display',serif] text-2xl font-bold mb-2">Restaurante La Tama</h3>
          <p className="text-primary-foreground/70 text-sm mb-4">Comida tradicional mexicana · Bar & Grill</p>
          <div className="flex flex-wrap justify-center gap-4 text-sm text-primary-foreground/60 mb-6">
            {NAV_LINKS.map((l) => (
              <a key={l.href} href={l.href} className="hover:text-primary-foreground transition-colors">{l.label}</a>
            ))}
          </div>
          <p className="text-primary-foreground/40 text-xs">© {new Date().getFullYear()} Restaurante La Tama. Todos los derechos reservados.</p>
        </div>
      </footer>
    </div>
  );
};

export default Index;
