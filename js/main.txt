const menuButton = document.querySelector(".menu-button");
const siteMenu = document.querySelector(".site-menu");

menuButton.addEventListener("click", () => {
  const isOpen = menuButton.getAttribute("aria-expanded") === "true";
  menuButton.setAttribute("aria-expanded", String(!isOpen));
  menuButton.setAttribute("aria-label", isOpen ? "Open menu" : "Close menu");
  siteMenu.classList.toggle("is-open", !isOpen);
});

const revealItems = document.querySelectorAll(
  ".world-section h2, .faq-list details"
);

const revealObserver = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("is-visible");
        revealObserver.unobserve(entry.target);
      }
    });
  },
  { threshold: 0.15 }
);

revealItems.forEach((item, index) => {
  item.style.setProperty("--reveal-delay", `${index * 90}ms`);
  revealObserver.observe(item);
});

const faqItems = document.querySelectorAll(".faq-list details");

faqItems.forEach((item) => {
  item.addEventListener("toggle", () => {
    if (!item.open) return;

    faqItems.forEach((otherItem) => {
      if (otherItem !== item) {
        otherItem.open = false;
      }
    });
  });
});

const hero = document.querySelector(".hero");
const heroCopy = document.querySelector(".hero-copy");

if (hero && heroCopy) {
  heroCopy.classList.add("hero-copy-ready");

  hero.addEventListener("mousemove", (event) => {
    const bounds = hero.getBoundingClientRect();
    const x = (event.clientX - bounds.left) / bounds.width - 0.5;
    const y = (event.clientY - bounds.top) / bounds.height - 0.5;

    hero.style.setProperty("--mouse-x", `${(x + 0.5) * 100}%`);
    hero.style.setProperty("--mouse-y", `${(y + 0.5) * 100}%`);
    heroCopy.style.transform =
      `translate(${x * 8}px, ${y * 6}px)`;
  });

  hero.addEventListener("mouseleave", () => {
    hero.style.setProperty("--mouse-x", "50%");
    hero.style.setProperty("--mouse-y", "50%");
    heroCopy.style.transform = "translate(0, 0)";
  });
}
