export default function MSRDigital() {  
  return (  
    <div className="min-h-screen bg-black text-white font-sans overflow-x-hidden">  
      {/* Navbar */}  
      <nav className="fixed top-0 w-full z-50 backdrop-blur-md bg-black/70 border-b border-zinc-800">  
        <div className="max-w-7xl mx-auto flex items-center justify-between px-6 py-4">  
          <h1 className="text-2xl font-bold tracking-wide">  
            MSR <span className="text-blue-500">Digital</span>  
          </h1>  
  
          <div className="hidden md:flex gap-8 text-zinc-300">  
            <a href="#services" className="hover:text-blue-500 transition">Services</a>  
            <a href="#pricing" className="hover:text-blue-500 transition">Pricing</a>  
            <a href="#about" className="hover:text-blue-500 transition">About</a>  
            <a href="#contact" className="hover:text-blue-500 transition">Contact</a>  
          </div>  
        </div>  
      </nav>  
  
      {/* Hero Section */}  
      <section className="relative flex flex-col items-center justify-center text-center px-6 py-40 bg-gradient-to-b from-black via-zinc-950 to-black">  
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(59,130,246,0.15),transparent_60%)]" />  
  
        <div className="relative z-10">  
          <div className="inline-block px-5 py-2 rounded-full border border-blue-500 text-blue-400 mb-6 text-sm tracking-wide">  
            DIGITAL SERVICES FOR STUDENTS & CREATORS  
          </div>  
  
          <h1 className="text-6xl md:text-8xl font-extrabold tracking-tight leading-tight">  
            MSR <span className="text-blue-500">Digital</span>  
          </h1>  
  
          <p className="mt-8 text-xl md:text-2xl text-zinc-300 max-w-3xl mx-auto leading-relaxed">  
            Premium Reel Editing, AI Services, PPT Making, Resume Creation & Creative Designs.  
          </p>  
  
          <div className="mt-10 flex flex-wrap gap-5 justify-center">  
            <button className="bg-blue-500 hover:bg-blue-600 transition px-8 py-4 rounded-2xl text-lg font-semibold shadow-2xl shadow-blue-500/20">  
              Start Your Order  
            </button>  
  
            <button className="border border-zinc-700 hover:border-blue-500 transition px-8 py-4 rounded-2xl text-lg font-semibold">  
              Explore Services  
            </button>  
          </div>  
        </div>  
      </section>  
  
      {/* Services */}  
      <section id="services" className="px-6 py-24 max-w-7xl mx-auto">  
        <div className="text-center mb-16">  
          <h2 className="text-5xl font-bold mb-4">What We Offer</h2>  
          <p className="text-zinc-400 text-lg max-w-2xl mx-auto">  
            Affordable and high-quality digital services designed for modern students, creators, and businesses.  
          </p>  
        </div>  
  
        <div className="grid md:grid-cols-3 gap-8">  
          {[  
            {  
              icon: '🎬',  
              title: 'Reel Editing',  
              desc: 'High-quality Instagram reels, YouTube shorts, cinematic edits, transitions & captions.'  
            },  
            {  
              icon: '📄',  
              title: 'Student Services',  
              desc: 'PPTs, assignments, resumes, project works, seminar content & academic support.'  
            },  
            {  
              icon: '🤖',  
              title: 'AI Solutions',  
              desc: 'Captions, scripts, design ideas, logo concepts & smart AI-powered digital help.'  
            }  
          ].map((item) => (  
            <div  
              key={item.title}  
              className="group bg-zinc-950 border border-zinc-800 hover:border-blue-500 transition rounded-[2rem] p-10 shadow-2xl"  
            >  
              <div className="text-6xl mb-6 group-hover:scale-110 transition">  
                {item.icon}  
              </div>  
  
              <h3 className="text-3xl font-semibold mb-4">{item.title}</h3>  
  
              <p className="text-zinc-400 leading-relaxed text-lg">  
                {item.desc}  
              </p>  
            </div>  
          ))}  
        </div>  
      </section>  
  
      {/* Why Choose Us */}  
      <section id="about" className="bg-zinc-950 py-24 px-6">  
        <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-14 items-center">  
          <div>  
            <h2 className="text-5xl font-bold mb-8 leading-tight">  
              Why Choose <span className="text-blue-500">MSR Digital?</span>  
            </h2>  
  
            <div className="space-y-6 text-zinc-300 text-lg leading-relaxed">  
              <p>⚡ Fast delivery with premium quality output.</p>  
              <p>🎯 Affordable pricing for students & creators.</p>  
              <p>📱 Modern aesthetic designs and edits.</p>  
              <p>🚀 Dedicated support and quick response.</p>  
            </div>  
          </div>  
  
          <div className="bg-black border border-zinc-800 rounded-[2rem] p-10 shadow-2xl">  
            <div className="grid grid-cols-2 gap-6 text-center">  
              <div>  
                <h3 className="text-5xl font-bold text-blue-500">24/7</h3>  
                <p className="text-zinc-400 mt-2">Support</p>  
              </div>  
  
              <div>  
                <h3 className="text-5xl font-bold text-blue-500">Fast</h3>  
                <p className="text-zinc-400 mt-2">Delivery</p>  
              </div>  
  
              <div>  
                <h3 className="text-5xl font-bold text-blue-500">100%</h3>  
                <p className="text-zinc-400 mt-2">Creative</p>  
              </div>  
  
              <div>  
                <h3 className="text-5xl font-bold text-blue-500">Premium</h3>  
                <p className="text-zinc-400 mt-2">Quality</p>  
              </div>  
            </div>  
          </div>  
        </div>  
      </section>  
  
      {/* Pricing */}  
      <section id="pricing" className="py-24 px-6 max-w-7xl mx-auto">  
        <div className="text-center mb-16">  
          <h2 className="text-5xl font-bold mb-4">Affordable Pricing</h2>  
          <p className="text-zinc-400 text-lg">Professional services starting at student-friendly prices.</p>  
        </div>  
  
        <div className="grid md:grid-cols-4 gap-8">  
          {[  
            ['Reel Edit', '₹99'],  
            ['PPT Making', '₹149'],  
            ['Resume', '₹79'],  
            ['Poster Design', '₹99'],  
          ].map(([title, price]) => (  
            <div  
              key={title}  
              className="bg-zinc-950 border border-zinc-800 hover:border-blue-500 transition rounded-[2rem] p-10 text-center shadow-xl"  
            >  
              <h3 className="text-2xl font-semibold mb-5">{title}</h3>  
              <p className="text-5xl font-extrabold text-blue-500">{price}</p>  
            </div>  
          ))}  
        </div>  
      </section>  
  
      {/* CTA */}  
      <section id="contact" className="relative py-28 px-6 text-center bg-gradient-to-b from-black to-zinc-950">  
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(59,130,246,0.12),transparent_60%)]" />  
  
        <div className="relative z-10 max-w-3xl mx-auto">  
          <h2 className="text-5xl md:text-6xl font-bold leading-tight mb-8">  
            Ready to Work With <span className="text-blue-500">MSR Digital?</span>  
          </h2>  
  
          <p className="text-zinc-400 text-xl leading-relaxed mb-10">  
            Contact us today for creative edits, digital solutions, and student services.  
          </p>  
  
          <div className="inline-block bg-blue-500 hover:bg-blue-600 transition px-10 py-5 rounded-2xl text-2xl font-semibold shadow-2xl shadow-blue-500/20 cursor-pointer">  
            @msrdigital  
          </div>  
        </div>  
      </section>  
    </div>  
  );  
}  
