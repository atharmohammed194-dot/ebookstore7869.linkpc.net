import React from "react";
import { ShoppingCart, BookOpen, NotebookPen } from "lucide-react";

export default function EbookStore() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-gray-950 via-gray-900 to-black text-white p-6">
      {/* Sticky Header */}
      <header className="fixed top-0 left-0 w-full z-50 bg-black/80 backdrop-blur border-b border-gray-800">
        <div className="max-w-6xl mx-auto flex items-center justify-between px-6 py-4">
          <div>
            <span className="font-bold text-lg">EbookStore7869</span>
            <span className="ml-4 text-sm text-gray-400">ebookstore7869.linkpc.net</span>
          </div>
          <a
            href="https://payhip.com/ebookstore7869"
            target="_blank"
            rel="noopener noreferrer"
            className="bg-white text-black px-5 py-2 rounded-xl font-semibold"
          >
            Buy Now
          </a>
        </div>
      </header>

      {/* Hero Section */}
      <section className="max-w-6xl mx-auto text-center py-32">
        <h1 className="text-5xl font-extrabold mb-6 tracking-tight">
          Modern Digital E‑Book Store
        </h1>
        <p className="text-gray-300 text-lg max-w-2xl mx-auto mb-10">
          Discover premium digital books, money‑making guides, and creative stories — instantly downloadable.
        </p>
        <a
          href="https://payhip.com/ebookstore7869"
          target="_blank"
          rel="noopener noreferrer"
          className="inline-block rounded-2xl px-8 py-4 text-lg font-semibold shadow-lg bg-white text-black"
        >
          Visit Store
        </a>
      </section>

      {/* Products Section */}
      <section className="max-w-6xl mx-auto grid md:grid-cols-3 gap-6">
        <div className="rounded-2xl bg-gray-900 shadow-xl p-6">
          <BookOpen className="w-10 h-10 mb-4" />
          <h2 className="text-xl font-semibold mb-2">ChatGPT Prompts That Make Money</h2>
          <p className="text-gray-400 mb-4">
            High‑income prompts designed for freelancing, automation, content creation, and digital products.
          </p>
          <p className="font-bold text-lg mb-4">$15.00</p>
          <a
            href="https://payhip.com/b/KO3TM"
            target="_blank"
            rel="noopener noreferrer"
            className="flex items-center justify-center gap-2 w-full rounded-xl bg-white text-black py-3 font-semibold"
          >
            <ShoppingCart /> Buy Now
          </a>
        </div>

        <div className="rounded-2xl bg-gray-900 shadow-xl p-6">
          <NotebookPen className="w-10 h-10 mb-4" />
          <h2 className="text-xl font-semibold mb-2">Digital Notebook</h2>
          <p className="text-gray-400 mb-4">
            A clean and simple digital notebook for planning, notes, and productivity.
          </p>
          <p className="font-bold text-lg mb-4">$3.99</p>
          <a
            href="https://payhip.com/b/h9GZW"
            target="_blank"
            rel="noopener noreferrer"
            className="flex items-center justify-center gap-2 w-full rounded-xl bg-white text-black py-3 font-semibold"
          >
            <ShoppingCart /> Buy Now
          </a>
        </div>

        <div className="rounded-2xl bg-gray-900 shadow-xl p-6">
          <BookOpen className="w-10 h-10 mb-4" />
          <h2 className="text-xl font-semibold mb-2">Paimon: The Wish Demon</h2>
          <p className="text-gray-400 mb-4">
            A dark, philosophical story exploring desire, contracts, and consequences.
          </p>
          <p className="font-bold text-lg mb-4">$15.00</p>
          <a
            href="https://payhip.com/b/XaCmI"
            target="_blank"
            rel="noopener noreferrer"
            className="flex items-center justify-center gap-2 w-full rounded-xl bg-white text-black py-3 font-semibold"
          >
            <ShoppingCart /> Buy Now
          </a>
        </div>
      </section>

      {/* Testimonials */}
      <section className="max-w-4xl mx-auto mt-24 text-center">
        <h2 className="text-3xl font-bold mb-6">What Customers Say</h2>
        <p className="text-gray-400">“High-quality content. Instant download and very useful.”</p>
        <p className="text-gray-500 mt-2">— Verified Buyer</p>
      </section>

      {/* Email Capture (ConvertKit) */}
      <section className="max-w-xl mx-auto mt-20 text-center">
        <h3 className="text-2xl font-semibold mb-4">Get Free Updates</h3>
        <p className="text-gray-400 mb-6">Join our email list for new releases & offers.</p>
        <form
          action="https://app.convertkit.com/forms/YOUR_FORM_ID/subscriptions"
          method="post"
          className="flex gap-2"
        >
          <input
            type="email"
            name="email_address"
            placeholder="Your email"
            className="flex-1 px-4 py-3 rounded-xl text-black"
          />
          <button type="submit" className="bg-white text-black px-6 rounded-xl font-semibold">
            Subscribe
          </button>
          <input type="hidden" name="tags[]" value="ebookstore7869" />
        </form>
      </section>

      {/* About */}
      <section className="max-w-4xl mx-auto mt-20 text-center">
        <h2 className="text-3xl font-bold mb-4">About the Creator</h2>
        <p className="text-gray-400">
          David Seal is a story writer, editor, and publisher. His work explores creativity, ambition, and deeper human truths.
        </p>
      </section>

      {/* Trust Badges */}
      <section className="flex justify-center gap-6 mt-20 text-gray-400 text-sm">
        <span>Visa</span>
        <span>Mastercard</span>
        <span>Instant Download</span>
      </section>

      {/* WhatsApp */}
      <a
        href="https://wa.me/917396441980"
        target="_blank"
        rel="noopener noreferrer"
        className="fixed bottom-6 right-6 bg-green-500 text-white px-5 py-3 rounded-full shadow-xl"
      >
        WhatsApp
      </a>

      <footer className="text-center mt-20 text-gray-500">
        © 2026 • Digital Products • Instant Download<br />
        <span className="text-gray-600">Official site: https://ebookstore7869.linkpc.net</span>
      </footer>

      {/* Netlify Deploy Instructions */}
      {/*
        1. Place robots.txt in /public:
           User-agent: *
           Allow: /
           Sitemap: https://ebookstore7869.linkpc.net/sitemap.xml

        2. Place sitemap.xml in /public:
           <?xml version="1.0" encoding="UTF-8"?>
           <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
             <url>
               <loc>https://ebookstore7869.linkpc.net/</loc>
               <lastmod>2026-01-15</lastmod>
               <priority>1.0</priority>
             </url>
           </urlset>

        3. Netlify Settings:
           - Build command: npm run build
           - Publish directory: dist (or build)
           - Base directory: leave empty
           - Custom domain: ebookstore7869.linkpc.net
           - Enable HTTPS

        4. Google Search Console:
           - Add property: ebookstore7869.linkpc.net
           - Verify via DNS
           - Submit sitemap
      */}
    </div>
  );
}
