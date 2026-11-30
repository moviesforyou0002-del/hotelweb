/**
 * La Maison - Main JavaScript
 * Classic/Elegant Restaurant Website
 */

(function() {
  'use strict';

  // ==========================================================================
  // Utility Functions
  // ==========================================================================

  const $ = (selector, context = document) => context.querySelector(selector);
  const $$ = (selector, context = document) => Array.from(context.querySelectorAll(selector));

  const debounce = (fn, delay) => {
    let timeoutId;
    return (...args) => {
      clearTimeout(timeoutId);
      timeoutId = setTimeout(() => fn.apply(this, args), delay);
    };
  };

  const throttle = (fn, limit) => {
    let inThrottle;
    return (...args) => {
      if (!inThrottle) {
        fn.apply(this, args);
        inThrottle = true;
        setTimeout(() => inThrottle = false, limit);
      }
    };
  };

  // ==========================================================================
  // Header Scroll Effect
  // ==========================================================================

  const header = $('#header');
  const handleHeaderScroll = throttle(() => {
    if (window.scrollY > 50) {
      header.classList.add('scrolled');
    } else {
      header.classList.remove('scrolled');
    }
  }, 50);

  window.addEventListener('scroll', handleHeaderScroll, { passive: true });

  // ==========================================================================
  // Mobile Navigation Toggle
  // ==========================================================================

  const navToggle = $('.nav__toggle');
  const navMenu = $('#nav-menu');

  if (navToggle && navMenu) {
    navToggle.addEventListener('click', () => {
      const isExpanded = navToggle.getAttribute('aria-expanded') === 'true';
      navToggle.setAttribute('aria-expanded', !isExpanded);
      navMenu.classList.toggle('is-open');
      document.body.style.overflow = isExpanded ? '' : 'hidden';
    });

    // Close menu when clicking a link
    $$('.nav__link', navMenu).forEach(link => {
      link.addEventListener('click', () => {
        navToggle.setAttribute('aria-expanded', 'false');
        navMenu.classList.remove('is-open');
        document.body.style.overflow = '';
      });
    });

    // Close menu on escape key
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && navMenu.classList.contains('is-open')) {
        navToggle.setAttribute('aria-expanded', 'false');
        navMenu.classList.remove('is-open');
        document.body.style.overflow = '';
        navToggle.focus();
      }
    });
  }

  // ==========================================================================
  // Smooth Scroll for Anchor Links
  // ==========================================================================

  $$('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', (e) => {
      const targetId = anchor.getAttribute('href');
      if (targetId === '#') return;

      const target = $(targetId);
      if (target) {
        e.preventDefault();
        const headerOffset = header?.offsetHeight || 80;
        const elementPosition = target.getBoundingClientRect().top;
        const offsetPosition = elementPosition + window.pageYOffset - headerOffset;

        window.scrollTo({
          top: offsetPosition,
          behavior: 'smooth'
        });

        target.focus({ preventScroll: true });
      }
    });
  });

  // ==========================================================================
  // Newsletter Form Handling
  // ==========================================================================

  const newsletterForm = $('#newsletter-form');
  if (newsletterForm) {
    newsletterForm.addEventListener('submit', async (e) => {
      e.preventDefault();

      const emailInput = $('#email');
      const submitBtn = $('.newsletter__submit', newsletterForm);
      const email = emailInput?.value.trim();

      if (!email || !isValidEmail(email)) {
        showFormError(emailInput, 'Please enter a valid email address');
        return;
      }

      clearFormError(emailInput);
      submitBtn.disabled = true;
      submitBtn.textContent = 'Subscribing...';

      try {
        // Simulate API call - replace with actual endpoint
        await simulateApiCall(1000);
        showToast('Thank you for subscribing!', 'success');
        newsletterForm.reset();
      } catch (error) {
        showToast('Something went wrong. Please try again.', 'error');
      } finally {
        submitBtn.disabled = false;
        submitBtn.textContent = 'Subscribe';
      }
    });
  }

  // ==========================================================================
  // Form Validation Helpers
  // ==========================================================================

  function isValidEmail(email) {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  function showFormError(input, message) {
    clearFormError(input);
    input.setAttribute('aria-invalid', 'true');
    const errorEl = document.createElement('span');
    errorEl.className = 'form-error';
    errorEl.textContent = message;
    errorEl.id = `${input.id}-error`;
    input.parentNode.appendChild(errorEl);
    input.setAttribute('aria-describedby', errorEl.id);
  }

  function clearFormError(input) {
    input.removeAttribute('aria-invalid');
    const errorId = input.getAttribute('aria-describedby');
    if (errorId) {
      const errorEl = document.getElementById(errorId);
      if (errorEl) errorEl.remove();
      input.removeAttribute('aria-describedby');
    }
  }

  // ==========================================================================
  // Toast Notifications
  // ==========================================================================

  let toastContainer = null;

  function getToastContainer() {
    if (!toastContainer) {
      toastContainer = document.createElement('div');
      toastContainer.className = 'toast-container';
      toastContainer.setAttribute('role', 'region');
      toastContainer.setAttribute('aria-label', 'Notifications');
      toastContainer.setAttribute('aria-live', 'polite');
      document.body.appendChild(toastContainer);
    }
    return toastContainer;
  }

  function showToast(message, type = 'info', duration = 5000) {
    const container = getToastContainer();
    const toast = document.createElement('div');
    toast.className = `toast toast--${type}`;
    toast.setAttribute('role', 'alert');
    toast.setAttribute('aria-live', 'assertive');
    toast.innerHTML = `
      <span class="toast__message">${escapeHtml(message)}</span>
      <button class="toast__close" aria-label="Dismiss">&times;</button>
    `;

    const closeBtn = toast.querySelector('.toast__close');
    closeBtn.addEventListener('click', () => removeToast(toast));

    container.appendChild(toast);

    // Trigger reflow for animation
    requestAnimationFrame(() => toast.classList.add('toast--visible'));

    const timeout = setTimeout(() => removeToast(toast), duration);

    toast.addEventListener('mouseenter', () => clearTimeout(timeout));
    toast.addEventListener('mouseleave', () => {
      // Restart timer on mouse leave
      setTimeout(() => removeToast(toast), 2000);
    });
  }

  function removeToast(toast) {
    toast.classList.remove('toast--visible');
    toast.addEventListener('transitionend', () => toast.remove(), { once: true });
  }

  function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
  }

  // ==========================================================================
  // Intersection Observer for Scroll Animations
  // ==========================================================================

  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (!prefersReducedMotion) {
    const observerOptions = {
      root: null,
      rootMargin: '0px 0px -10% 0px',
      threshold: 0.1
    };

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-in');
          observer.unobserve(entry.target);
        }
      });
    }, observerOptions);

    // Observe elements with animation classes
    $$('[data-animate]').forEach(el => observer.observe(el));
  } else {
    // Immediately show animations for reduced motion
    $$('[data-animate]').forEach(el => el.classList.add('animate-in'));
  }

  // ==========================================================================
  // Image Lazy Loading (fallback for browsers without native support)
  // ==========================================================================

  if ('loading' in HTMLImageElement.prototype) {
    // Native lazy loading supported
    $$('img[loading="lazy"]').forEach(img => {
      img.addEventListener('load', () => img.classList.add('loaded'));
    });
  } else {
    // Fallback for older browsers
    const lazyImages = $$('img[loading="lazy"]');
    const lazyObserver = new IntersectionObserver((entries, obs) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const img = entry.target;
          if (img.dataset.src) {
            img.src = img.dataset.src;
            img.removeAttribute('data-src');
          }
          img.classList.add('loaded');
          obs.unobserve(img);
        }
      });
    });

    lazyImages.forEach(img => lazyObserver.observe(img));
  }

  // ==========================================================================
  // Reservation Form (if on reservations page)
  // ==========================================================================

  const reservationForm = $('#reservation-form');
  if (reservationForm) {
    initReservationForm();
  }

  function initReservationForm() {
    const dateInput = $('#reservation-date');
    const timeInput = $('#reservation-time');
    const partyInput = $('#reservation-party');

    // Set min date to today
    if (dateInput) {
      const today = new Date().toISOString().split('T')[0];
      dateInput.setAttribute('min', today);

      // Set max date to 90 days from now
      const maxDate = new Date();
      maxDate.setDate(maxDate.getDate() + 90);
      dateInput.setAttribute('max', maxDate.toISOString().split('T')[0]);
    }

    // Form submission
    reservationForm.addEventListener('submit', async (e) => {
      e.preventDefault();

      const formData = new FormData(reservationForm);
      const data = Object.fromEntries(formData.entries());

      // Validate required fields
      const requiredFields = ['name', 'email', 'phone', 'date', 'time', 'party'];
      const missingFields = requiredFields.filter(field => !data[field]);

      if (missingFields.length > 0) {
        showToast('Please fill in all required fields', 'error');
        return;
      }

      if (!isValidEmail(data.email)) {
        showFormError($('#email'), 'Please enter a valid email address');
        return;
      }

      const submitBtn = reservationForm.querySelector('button[type="submit"]');
      submitBtn.disabled = true;
      submitBtn.textContent = 'Booking...';

      try {
        await simulateApiCall(1500);
        showToast('Reservation request submitted! We\'ll confirm via email shortly.', 'success');
        reservationForm.reset();
      } catch (error) {
        showToast('Unable to process reservation. Please call us directly.', 'error');
      } finally {
        submitBtn.disabled = false;
        submitBtn.textContent = 'Request Reservation';
      }
    });
  }

  // ==========================================================================
  // Menu Tabs (for menu.html and order.html)
  // ==========================================================================

  function initMenuTabs() {
    const tabs = $$('.menu-tab');
    const panels = $$('.menu-panel');

    if (!tabs.length) return;

    tabs.forEach(tab => {
      tab.addEventListener('click', () => {
        const targetId = tab.getAttribute('aria-controls');
        const targetPanel = document.getElementById(targetId);

        // Update tabs
        tabs.forEach(t => {
          t.classList.remove('is-active');
          t.setAttribute('aria-selected', 'false');
          t.setAttribute('tabindex', '-1');
        });
        tab.classList.add('is-active');
        tab.setAttribute('aria-selected', 'true');
        tab.setAttribute('tabindex', '0');

        // Update panels
        panels.forEach(p => {
          p.hidden = true;
          p.classList.remove('is-active');
        });
        if (targetPanel) {
          targetPanel.hidden = false;
          targetPanel.classList.add('is-active');
        }
      });

      // Keyboard navigation
      tab.addEventListener('keydown', (e) => {
        let targetTab = null;
        const index = tabs.indexOf(tab);

        if (e.key === 'ArrowRight' || e.key === 'ArrowDown') {
          e.preventDefault();
          targetTab = tabs[(index + 1) % tabs.length];
        } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
          e.preventDefault();
          targetTab = tabs[(index - 1 + tabs.length) % tabs.length];
        } else if (e.key === 'Home') {
          e.preventDefault();
          targetTab = tabs[0];
        } else if (e.key === 'End') {
          e.preventDefault();
          targetTab = tabs[tabs.length - 1];
        }

        if (targetTab) {
          targetTab.focus();
          targetTab.click();
        }
      });
    });
  }

  // Initialize menu tabs on DOM ready
  initMenuTabs();

  // ==========================================================================
  // Order Form / Cart (if on order page)
  // ==========================================================================

  function initOrderPage() {
    // Only run on order page
    if (!document.querySelector('.menu-item-card__add')) return;

    let cart = JSON.parse(localStorage.getItem('lamaison_cart') || '[]');
    updateCartUI();

    // Add to cart buttons (order page uses .menu-item-card__add)
    $$('.menu-item-card__add').forEach(btn => {
      btn.addEventListener('click', () => {
        const itemId = btn.dataset.id;
        const itemName = btn.dataset.name;
        const itemPrice = parseFloat(btn.dataset.price);
        const itemCategory = btn.dataset.category;

        addToCart({ id: itemId, name: itemName, price: itemPrice, category: itemCategory });
        showToast(`${itemName} added to order`, 'success');
      });
    });

    // Cart drawer
    const cartDrawer = $('#cart-drawer');
    const cartClose = $('#cart-close');
    const cartOverlay = $('#cart-overlay');
    const cartTrigger = $('.nav__link--order'); // The "Order Online" link in nav

    function openCart() {
      cartDrawer.classList.add('open');
      cartOverlay?.classList.add('visible');
      document.body.style.overflow = 'hidden';
      cartClose?.focus();
    }

    function closeCart() {
      cartDrawer.classList.remove('open');
      cartOverlay?.classList.remove('visible');
      document.body.style.overflow = '';
    }

    if (cartTrigger && cartDrawer) {
      cartTrigger.addEventListener('click', (e) => {
        // Only open cart if on order page
        if (document.body.dataset.page === 'order') {
          e.preventDefault();
          openCart();
        }
      });
    }

    cartClose?.addEventListener('click', closeCart);
    cartOverlay?.addEventListener('click', closeCart);

    // Close cart on escape
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && cartDrawer?.classList.contains('open')) {
        closeCart();
      }
    });

    function addToCart(item) {
      const existing = cart.find(i => i.id === item.id);
      if (existing) {
        existing.quantity += 1;
      } else {
        cart.push({ ...item, quantity: 1 });
      }
      saveCart();
      updateCartUI();
    }

    function removeFromCart(itemId) {
      cart = cart.filter(i => i.id !== itemId);
      saveCart();
      updateCartUI();
    }

    function updateQuantity(itemId, quantity) {
      const item = cart.find(i => i.id === itemId);
      if (item) {
        if (quantity <= 0) {
          removeFromCart(itemId);
        } else {
          item.quantity = quantity;
          saveCart();
          updateCartUI();
        }
      }
    }

    function saveCart() {
      localStorage.setItem('lamaison_cart', JSON.stringify(cart));
    }

    function updateCartUI() {
      const cartCount = $('#cart-count');
      const cartItems = $('#cart-items');
      const cartSubtotal = $('#cart-subtotal');
      const cartTax = $('#cart-tax');
      const cartTotal = $('#cart-total');
      const cartFooter = $('#cart-footer');
      const cartEmpty = $('#cart-empty');
      const cartMinimum = $('#cart-minimum');
      const cartMinimumRemaining = $('#cart-minimum-remaining');

      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
      const tax = subtotal * 0.08875;
      const total = subtotal + tax;
      const minimumOrder = 35;
      const remaining = Math.max(0, minimumOrder - subtotal);

      if (cartCount) {
        cartCount.textContent = totalItems;
        cartCount.style.display = totalItems > 0 ? 'flex' : 'none';
      }

      if (cartItems) {
        if (cart.length === 0) {
          cartItems.innerHTML = '';
          cartEmpty.hidden = false;
          cartFooter?.hidden = true;
        } else {
          cartEmpty.hidden = true;
          cartFooter?.hidden = false;
          cartItems.innerHTML = cart.map(item => `
            <div class="cart-item" data-id="${escapeHtml(item.id)}">
              <div class="cart-item__info">
                <h4 class="cart-item__name">${escapeHtml(item.name)}</h4>
                <p class="cart-item__price">$${item.price.toFixed(2)} each</p>
              </div>
              <div class="cart-item__controls">
                <button class="cart-item__qty-btn" data-action="decrease" aria-label="Decrease quantity">−</button>
                <span class="cart-item__qty">${item.quantity}</span>
                <button class="cart-item__qty-btn" data-action="increase" aria-label="Increase quantity">+</button>
                <button class="cart-item__remove" aria-label="Remove ${escapeHtml(item.name)}">&times;</button>
              </div>
            </div>
          `).join('');

          // Add event listeners to quantity buttons
          $$('.cart-item__qty-btn', cartItems).forEach(btn => {
            btn.addEventListener('click', () => {
              const itemId = btn.closest('.cart-item').dataset.id;
              const action = btn.dataset.action;
              const item = cart.find(i => i.id === itemId);
              if (item) {
                updateQuantity(itemId, action === 'increase' ? item.quantity + 1 : item.quantity - 1);
              }
            });
          });

          $$('.cart-item__remove', cartItems).forEach(btn => {
            btn.addEventListener('click', () => {
              const itemId = btn.closest('.cart-item').dataset.id;
              removeFromCart(itemId);
            });
          });
        }
      }

      if (cartSubtotal) cartSubtotal.textContent = `$${subtotal.toFixed(2)}`;
      if (cartTax) cartTax.textContent = `$${tax.toFixed(2)}`;
      if (cartTotal) cartTotal.textContent = `$${total.toFixed(2)}`;
      if (cartMinimumRemaining) cartMinimumRemaining.textContent = `$${remaining.toFixed(2)}`;

      const checkoutBtn = $('#checkout-btn');
      if (checkoutBtn) {
        const canCheckout = cart.length > 0 && subtotal >= minimumOrder;
        checkoutBtn.disabled = !canCheckout;
        if (!canCheckout && cart.length > 0) {
          checkoutBtn.textContent = `Minimum $${minimumOrder} (add $${remaining.toFixed(2)} more)`;
        } else {
          checkoutBtn.textContent = 'Proceed to Checkout';
        }
      }
    }

    // Checkout
    const checkoutBtn = $('#checkout-btn');
    if (checkoutBtn) {
      checkoutBtn.addEventListener('click', async () => {
        if (cart.length === 0) return;

        const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
        if (subtotal < 35) return;

        checkoutBtn.disabled = true;
        checkoutBtn.textContent = 'Processing...';

        try {
          await simulateApiCall(2000);
          showToast('Order placed successfully! Confirmation sent to your email.', 'success');
          cart = [];
          saveCart();
          updateCartUI();
          closeCart();
        } catch (error) {
          showToast('Unable to process order. Please try again.', 'error');
        } finally {
          checkoutBtn.disabled = false;
          checkoutBtn.textContent = 'Proceed to Checkout';
        }
      });
    }
  }

  // Initialize order page on DOM ready
  initOrderPage();

  // ==========================================================================
  // Reservation Form (if on reservations page)
  // ==========================================================================

  const reservationForm = $('#reservation-form');
  if (reservationForm) {
    initReservationForm();
  }

  function initReservationForm() {
    const dateInput = $('#reservation-date');
    const timeInput = $('#reservation-time');
    const partyInput = $('#reservation-party');

    // Set min date to today
    if (dateInput) {
      const today = new Date().toISOString().split('T')[0];
      dateInput.setAttribute('min', today);

      // Set max date to 90 days from now
      const maxDate = new Date();
      maxDate.setDate(maxDate.getDate() + 90);
      dateInput.setAttribute('max', maxDate.toISOString().split('T')[0]);
    }

    // Form submission
    reservationForm.addEventListener('submit', async (e) => {
      e.preventDefault();

      const formData = new FormData(reservationForm);
      const data = Object.fromEntries(formData.entries());

      // Validate required fields
      const requiredFields = ['name', 'email', 'phone', 'date', 'time', 'party'];
      const missingFields = requiredFields.filter(field => !data[field]);

      if (missingFields.length > 0) {
        showToast('Please fill in all required fields', 'error');
        return;
      }

      if (!isValidEmail(data.email)) {
        showFormError($('#email'), 'Please enter a valid email address');
        return;
      }

      const submitBtn = reservationForm.querySelector('button[type="submit"]');
      submitBtn.disabled = true;
      submitBtn.textContent = 'Booking...';

      try {
        await simulateApiCall(1500);
        showToast('Reservation request submitted! We\'ll confirm via email shortly.', 'success');
        reservationForm.reset();
      } catch (error) {
        showToast('Unable to process reservation. Please call us directly.', 'error');
      } finally {
        submitBtn.disabled = false;
        submitBtn.textContent = 'Request Reservation';
      }
    });
  }

  // ==========================================================================
  // Event Inquiry Form (if on events page)
  // ==========================================================================

  const eventForm = $('#event-form');
  if (eventForm) {
    initEventForm();
  }

  function initEventForm() {
    const dateInput = $('#event-date');

    // Set min date to tomorrow
    if (dateInput) {
      const tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      dateInput.setAttribute('min', tomorrow.toISOString().split('T')[0]);

      // Set max date to 1 year from now
      const maxDate = new Date();
      maxDate.setFullYear(maxDate.getFullYear() + 1);
      dateInput.setAttribute('max', maxDate.toISOString().split('T')[0]);
    }

    eventForm.addEventListener('submit', async (e) => {
      e.preventDefault();

      const formData = new FormData(eventForm);
      const data = Object.fromEntries(formData.entries());

      const requiredFields = ['name', 'email', 'phone', 'type', 'date', 'guests', 'details'];
      const missingFields = requiredFields.filter(field => !data[field]);

      if (missingFields.length > 0) {
        showToast('Please fill in all required fields', 'error');
        return;
      }

      if (!isValidEmail(data.email)) {
        showFormError($('#event-email'), 'Please enter a valid email address');
        return;
      }

      const submitBtn = eventForm.querySelector('button[type="submit"]');
      submitBtn.disabled = true;
      submitBtn.textContent = 'Submitting...';

      try {
        await simulateApiCall(1500);
        showToast('Event inquiry submitted! Our events team will contact you within 24 hours.', 'success');
        eventForm.reset();
      } catch (error) {
        showToast('Unable to submit inquiry. Please call us directly.', 'error');
      } finally {
        submitBtn.disabled = false;
        submitBtn.textContent = 'Submit Inquiry';
      }
    });
  }

    function addToCart(item) {
      const existing = cart.find(i => i.id === item.id);
      if (existing) {
        existing.quantity += 1;
      } else {
        cart.push({ ...item, quantity: 1 });
      }
      saveCart();
      updateCartUI();
    }

    function removeFromCart(itemId) {
      cart = cart.filter(i => i.id !== itemId);
      saveCart();
      updateCartUI();
    }

    function updateQuantity(itemId, quantity) {
      const item = cart.find(i => i.id === itemId);
      if (item) {
        if (quantity <= 0) {
          removeFromCart(itemId);
        } else {
          item.quantity = quantity;
          saveCart();
          updateCartUI();
        }
      }
    }

    function saveCart() {
      localStorage.setItem('lamaison_cart', JSON.stringify(cart));
    }

    function updateCartUI() {
      const cartCount = $('#cart-count');
      const cartItems = $('#cart-items');
      const cartSubtotal = $('#cart-subtotal');
      const cartTotal = $('#cart-total');

      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);

      if (cartCount) cartCount.textContent = totalItems;
      if (cartCount) cartCount.style.display = totalItems > 0 ? 'flex' : 'none';

      if (cartItems) {
        cartItems.innerHTML = cart.map(item => `
          <div class="cart-item" data-id="${escapeHtml(item.id)}">
            <div class="cart-item__info">
              <h4 class="cart-item__name">${escapeHtml(item.name)}</h4>
              <p class="cart-item__price">$${item.price.toFixed(2)} each</p>
            </div>
            <div class="cart-item__controls">
              <button class="cart-item__qty-btn" data-action="decrease" aria-label="Decrease quantity">−</button>
              <span class="cart-item__qty">${item.quantity}</span>
              <button class="cart-item__qty-btn" data-action="increase" aria-label="Increase quantity">+</button>
              <button class="cart-item__remove" aria-label="Remove ${escapeHtml(item.name)}">&times;</button>
            </div>
          </div>
        `).join('');

        // Add event listeners to quantity buttons
        $$('.cart-item__qty-btn', cartItems).forEach(btn => {
          btn.addEventListener('click', () => {
            const itemId = btn.closest('.cart-item').dataset.id;
            const action = btn.dataset.action;
            const item = cart.find(i => i.id === itemId);
            if (item) {
              updateQuantity(itemId, action === 'increase' ? item.quantity + 1 : item.quantity - 1);
            }
          });
        });

        $$('.cart-item__remove', cartItems).forEach(btn => {
          btn.addEventListener('click', () => {
            const itemId = btn.closest('.cart-item').dataset.id;
            removeFromCart(itemId);
          });
        });
      }

      if (cartSubtotal) cartSubtotal.textContent = `$${subtotal.toFixed(2)}`;
      if (cartTotal) cartTotal.textContent = `$${subtotal.toFixed(2)}`;

      const checkoutBtn = $('#checkout-btn');
      if (checkoutBtn) {
        checkoutBtn.disabled = cart.length === 0;
      }
    }

    function openCart() {
      cartDrawer.classList.add('open');
      cartOverlay?.classList.add('visible');
      document.body.style.overflow = 'hidden';
      cartClose?.focus();
    }

    function closeCart() {
      cartDrawer.classList.remove('open');
      cartOverlay?.classList.remove('visible');
      document.body.style.overflow = '';
    }

    // Checkout
    const checkoutBtn = $('#checkout-btn');
    if (checkoutBtn) {
      checkoutBtn.addEventListener('click', async () => {
        if (cart.length === 0) return;

        checkoutBtn.disabled = true;
        checkoutBtn.textContent = 'Processing...';

        try {
          await simulateApiCall(2000);
          showToast('Order placed successfully! Confirmation sent to your email.', 'success');
          cart = [];
          saveCart();
          updateCartUI();
          closeCart();
        } catch (error) {
          showToast('Unable to process order. Please try again.', 'error');
        } finally {
          checkoutBtn.disabled = false;
          checkoutBtn.textContent = 'Place Order';
        }
      });
    }
  }

  // ==========================================================================
  // API Simulation
  // ==========================================================================

  function simulateApiCall(delay = 1000) {
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        // Simulate 90% success rate
        if (Math.random() > 0.1) {
          resolve({ success: true });
        } else {
          reject(new Error('API Error'));
        }
      }, delay);
    });
  }

  // ==========================================================================
  // Gallery Lightbox (for events/about pages)
  // ==========================================================================

  $$('.gallery__image').forEach(img => {
    img.addEventListener('click', () => openLightbox(img.src, img.alt));
  });

  function openLightbox(src, alt) {
    const lightbox = document.createElement('div');
    lightbox.className = 'lightbox';
    lightbox.setAttribute('role', 'dialog');
    lightbox.setAttribute('aria-modal', 'true');
    lightbox.setAttribute('aria-label', 'Image gallery');
    lightbox.innerHTML = `
      <div class="lightbox__overlay"></div>
      <button class="lightbox__close" aria-label="Close lightbox">&times;</button>
      <div class="lightbox__content">
        <img src="${src}" alt="${escapeHtml(alt)}" class="lightbox__image">
      </div>
      <button class="lightbox__prev" aria-label="Previous image">‹</button>
      <button class="lightbox__next" aria-label="Next image">›</button>
    `;

    document.body.appendChild(lightbox);
    document.body.style.overflow = 'hidden';

    requestAnimationFrame(() => lightbox.classList.add('lightbox--visible'));

    const closeLightbox = () => {
      lightbox.classList.remove('lightbox--visible');
      lightbox.addEventListener('transitionend', () => {
        lightbox.remove();
        document.body.style.overflow = '';
      }, { once: true });
    };

    lightbox.querySelector('.lightbox__close').addEventListener('click', closeLightbox);
    lightbox.querySelector('.lightbox__overlay').addEventListener('click', closeLightbox);

    document.addEventListener('keydown', function handleKeydown(e) {
      if (e.key === 'Escape') {
        closeLightbox();
        document.removeEventListener('keydown', handleKeydown);
      }
    });
  }

  // ==========================================================================
  // Initialize on DOM Ready
  // ==========================================================================

  document.addEventListener('DOMContentLoaded', () => {
    // Add loaded class to body for CSS transitions
    document.body.classList.add('loaded');

    // Initialize any page-specific components
    const currentPage = document.body.dataset.page;
    if (currentPage) {
      window.dispatchEvent(new CustomEvent('page:init', { detail: { page: currentPage } }));
    }
  });

})();

// ==========================================================================
// Additional CSS for JS Components (injected via JS for isolation)
// ==========================================================================

const jsStyles = `
  /* Toast Styles */
  .toast-container {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    z-index: 1000;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    pointer-events: none;
  }

  .toast {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 1rem 1.5rem;
    background: #2D2A27;
    color: #FAF8F5;
    border-radius: 8px;
    box-shadow: 0 12px 32px rgba(26, 24, 22, 0.2);
    min-width: 280px;
    max-width: 400px;
    transform: translateX(120%);
    opacity: 0;
    transition: all 0.3s ease;
    pointer-events: auto;
  }

  .toast--visible { transform: translateX(0); opacity: 1; }
  .toast--success { border-left: 4px solid #27AE60; }
  .toast--error { border-left: 4px solid #C0392B; }
  .toast--info { border-left: 4px solid #C8A96E; }

  .toast__close {
    background: none;
    border: none;
    color: inherit;
    font-size: 1.5rem;
    line-height: 1;
    cursor: pointer;
    opacity: 0.6;
    padding: 0;
    transition: opacity 0.2s;
  }
  .toast__close:hover { opacity: 1; }

  /* Cart Drawer */
  #cart-drawer {
    position: fixed;
    top: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    max-width: 420px;
    background: #FAF8F5;
    border-left: 1px solid #E8E2DA;
    z-index: 300;
    display: flex;
    flex-direction: column;
    transform: translateX(100%);
    transition: transform 0.3s ease;
  }
  #cart-drawer.open { transform: translateX(0); }
  #cart-overlay {
    position: fixed;
    inset: 0;
    background: rgba(26, 24, 22, 0.5);
    z-index: 299;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
  }
  #cart-overlay.visible { opacity: 1; visibility: visible; }

  /* Lightbox */
  .lightbox {
    position: fixed;
    inset: 0;
    z-index: 400;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
  }
  .lightbox--visible { opacity: 1; visibility: visible; }
  .lightbox__overlay {
    position: absolute;
    inset: 0;
    background: rgba(26, 24, 22, 0.95);
  }
  .lightbox__close {
    position: absolute;
    top: 1.5rem;
    right: 1.5rem;
    width: 48px;
    height: 48px;
    border: none;
    background: rgba(250, 248, 245, 0.1);
    color: #FAF8F5;
    border-radius: 50%;
    font-size: 1.5rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s;
  }
  .lightbox__close:hover { background: rgba(250, 248, 245, 0.2); }
  .lightbox__image { max-width: 90vw; max-height: 80vh; object-fit: contain; }
  .lightbox__prev, .lightbox__next {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    width: 60px;
    height: 60px;
    border: none;
    background: rgba(250, 248, 245, 0.1);
    color: #FAF8F5;
    border-radius: 50%;
    font-size: 2rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s;
  }
  .lightbox__prev:hover, .lightbox__next:hover { background: rgba(250, 248, 245, 0.2); }
  .lightbox__prev { left: 2rem; }
  .lightbox__next { right: 2rem; }

  /* Animation classes */
  [data-animate] { opacity: 0; transform: translateY(20px); transition: all 0.6s ease; }
  [data-animate].animate-in { opacity: 1; transform: translateY(0); }

  /* Form validation */
  .form-input[aria-invalid="true"] {
    border-color: #C0392B;
  }

  /* Cart count badge */
  #cart-count {
    position: absolute;
    top: -8px;
    right: -8px;
    min-width: 18px;
    height: 18px;
    background: #C8A96E;
    color: #2D2A27;
    border-radius: 9999px;
    font-size: 0.7rem;
    font-weight: 600;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 0 5px;
  }
`;

// Inject styles
const styleSheet = document.createElement('style');
styleSheet.textContent = jsStyles;
document.head.appendChild(styleSheet);
