<script>
  let open = $state(false);
  let type = $state('idea');
  let name = $state('');
  let content = $state('');
  let submitting = $state(false);
  let submitted = $state(false);
  let error = $state('');

  const API_URL = 'https://wbplan-api.satwikads2004.workers.dev';

  async function handleSubmit() {
    if (!name.trim() || !content.trim()) {
      error = 'Please fill in all fields';
      return;
    }
    error = '';
    submitting = true;
    try {
      const res = await fetch(`${API_URL}/api/submit`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ type, name: name.trim(), content: content.trim() })
      });
      const data = await res.json();
      if (data.success) {
        submitted = true;
        name = '';
        content = '';
        setTimeout(() => { submitted = false; }, 3000);
      } else {
        error = 'Submission failed. Please try again.';
      }
    } catch (e) {
      error = 'Network error. Please try again.';
    }
    submitting = false;
  }

  function toggleOpen() {
    open = !open;
    if (!open) {
      submitted = false;
      error = '';
    }
  }
</script>

<!-- Floating Button -->
<button class="submit-fab" onclick={toggleOpen} aria-label="Submit idea or correction">
  {#if open}
    <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
      <path d="M4 4L16 16M16 4L4 16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
    </svg>
  {:else}
    <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
      <path d="M10 4V16M4 10H16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
    </svg>
  {/if}
</button>

<!-- Panel -->
{#if open}
  <div class="submit-panel">
    <div class="panel-header">
      <span class="panel-title">💡 Submit to Sonar Bangla Revival</span>
    </div>

    {#if submitted}
      <div class="submit-success">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
          <circle cx="16" cy="16" r="14" fill="#10b981" fill-opacity="0.15" stroke="#10b981" stroke-width="2"/>
          <path d="M10 16L14 20L22 12" stroke="#10b981" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <p>Thank you! Your {type} has been submitted.</p>
      </div>
    {:else}
      <div class="type-toggle">
        <button class="type-btn" class:active={type === 'idea'} onclick={() => type = 'idea'}>
          💡 New Idea
        </button>
        <button class="type-btn" class:active={type === 'correction'} onclick={() => type = 'correction'}>
          🔧 Correction
        </button>
      </div>

      <div class="form-field">
        <label for="sub-name">Your Name</label>
        <input id="sub-name" type="text" bind:value={name} placeholder="Enter your name" />
      </div>

      <div class="form-field">
        <label for="sub-content">{type === 'idea' ? 'Your Idea' : 'What needs correction?'}</label>
        <textarea id="sub-content" bind:value={content} placeholder={type === 'idea' ? 'Describe your idea for improving the plan...' : 'Describe what needs to be corrected...'}></textarea>
      </div>

      {#if error}
        <p class="form-error">{error}</p>
      {/if}

      <button class="submit-btn" onclick={handleSubmit} disabled={submitting}>
        {submitting ? 'Submitting...' : 'Submit ' + (type === 'idea' ? 'Idea' : 'Correction')}
      </button>

      <div class="panel-links">
        <a href="/ideas" target="_blank">View all ideas →</a>
        <a href="/corrections" target="_blank">View all corrections →</a>
      </div>
    {/if}
  </div>
{/if}

<style>
  .submit-fab {
    position: fixed;
    bottom: 24px;
    right: 24px;
    z-index: 1001;
    width: 52px;
    height: 52px;
    border-radius: 50%;
    background: linear-gradient(135deg, #f8b400 0%, #e6a200 100%);
    color: #0a1628;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 20px rgba(248, 180, 0, 0.4);
    transition: all 0.3s ease;
  }
  .submit-fab:hover {
    transform: scale(1.1);
    box-shadow: 0 6px 28px rgba(248, 180, 0, 0.5);
  }

  .submit-panel {
    position: fixed;
    bottom: 88px;
    right: 24px;
    z-index: 1001;
    width: 340px;
    max-height: 80vh;
    background: #fff;
    border-radius: 16px;
    box-shadow: 0 8px 40px rgba(0, 0, 0, 0.2);
    overflow-y: auto;
    animation: slideUp 0.3s ease;
  }

  @keyframes slideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .panel-header {
    padding: 16px 20px;
    border-bottom: 1px solid #e2e8f0;
    background: linear-gradient(135deg, #0a1628, #0f4c75);
    border-radius: 16px 16px 0 0;
  }
  .panel-title {
    font-family: 'Inter', sans-serif;
    font-size: 14px;
    font-weight: 700;
    color: #f8b400;
  }

  .type-toggle {
    display: flex;
    gap: 8px;
    padding: 16px 20px 8px;
  }
  .type-btn {
    flex: 1;
    padding: 8px 12px;
    border-radius: 8px;
    border: 2px solid #e2e8f0;
    background: #f8fafc;
    font-size: 13px;
    font-weight: 600;
    color: #5a6275;
    cursor: pointer;
    transition: all 0.2s;
  }
  .type-btn.active {
    border-color: #f8b400;
    background: rgba(248, 180, 0, 0.08);
    color: #0a1628;
  }

  .form-field {
    padding: 8px 20px;
  }
  .form-field label {
    display: block;
    font-size: 12px;
    font-weight: 600;
    color: #5a6275;
    margin-bottom: 4px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .form-field input,
  .form-field textarea {
    width: 100%;
    padding: 10px 12px;
    border: 1.5px solid #e2e8f0;
    border-radius: 8px;
    font-size: 14px;
    font-family: 'Inter', sans-serif;
    color: #1a1a2e;
    background: #f8fafc;
    transition: border-color 0.2s;
    box-sizing: border-box;
  }
  .form-field input:focus,
  .form-field textarea:focus {
    outline: none;
    border-color: #f8b400;
    background: #fff;
  }
  .form-field textarea {
    min-height: 100px;
    resize: vertical;
  }

  .form-error {
    padding: 0 20px;
    font-size: 13px;
    color: #ef4444;
  }

  .submit-btn {
    display: block;
    width: calc(100% - 40px);
    margin: 12px 20px 8px;
    padding: 10px 16px;
    border-radius: 8px;
    border: none;
    background: linear-gradient(135deg, #0a1628, #0f4c75);
    color: #f8b400;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
  }
  .submit-btn:hover {
    background: linear-gradient(135deg, #0f4c75, #3282b8);
  }
  .submit-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .panel-links {
    display: flex;
    justify-content: space-between;
    padding: 8px 20px 16px;
  }
  .panel-links a {
    font-size: 12px;
    color: #3282b8;
    text-decoration: none;
    font-weight: 500;
  }
  .panel-links a:hover {
    text-decoration: underline;
  }

  .submit-success {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 32px 20px;
    text-align: center;
  }
  .submit-success p {
    margin-top: 12px;
    font-size: 14px;
    color: #10b981;
    font-weight: 600;
  }

  @media (max-width: 480px) {
    .submit-panel {
      width: calc(100vw - 32px);
      right: 16px;
      bottom: 84px;
    }
  }
</style>
