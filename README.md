<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Web3 Wallet Prototype</title>
  <script src="https://tailwindcss.com"></script>
</head>
<body class="bg-slate-900 text-white min-h-screen flex items-center justify-center p-4">

  <div class="w-full max-w-md bg-slate-800 rounded-2xl shadow-xl border border-slate-700 overflow-hidden">
    <!-- Header -->
    <div class="p-5 border-b border-slate-700 flex justify-between items-center">
      <div class="flex items-center space-x-2">
        <div class="w-3 h-3 rounded-full bg-emerald-400"></div>
        <span class="font-semibold text-sm text-slate-300">Ethereum Mainnet</span>
      </div>
      <button id="copyBtn" class="text-xs bg-slate-700 hover:bg-slate-600 px-3 py-1.5 rounded-lg transition">
        0x71C...89A4
      </button>
    </div>

    <!-- Balance Section -->
    <div class="p-6 text-center">
      <p class="text-slate-400 text-sm mb-1">Total Balance</p>
      <h1 id="totalBalance" class="text-4xl font-bold tracking-tight">$4,250.00</h1>
      
      <!-- Action Buttons -->
      <div class="grid grid-cols-3 gap-3 mt-6">
        <button onclick="openModal('Send')" class="bg-blue-600 hover:bg-blue-500 py-2.5 rounded-xl font-medium text-sm transition">
          Send
        </button>
        <button onclick="openModal('Receive')" class="bg-slate-700 hover:bg-slate-600 py-2.5 rounded-xl font-medium text-sm transition">
          Receive
        </button>
        <button onclick="openModal('Swap')" class="bg-slate-700 hover:bg-slate-600 py-2.5 rounded-xl font-medium text-sm transition">
          Swap
        </button>
      </div>
    </div>

    <!-- Asset List -->
    <div class="px-5 pb-6">
      <h2 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3">Assets</h2>
      <div id="assetList" class="space-y-3">
        <!-- Populated by JS -->
      </div>
    </div>
  </div>

  <!-- Simple Action Modal -->
  <div id="actionModal" class="hidden fixed inset-0 bg-black/70 flex items-center justify-center p-4">
    <div class="bg-slate-800 border border-slate-700 rounded-2xl w-full max-w-sm p-6">
      <div class="flex justify-between items-center mb-4">
        <h3 id="modalTitle" class="text-lg font-bold">Action</h3>
        <button onclick="closeModal()" class="text-slate-400 hover:text-white">&times;</button>
      </div>
      <div id="modalBody" class="text-sm text-slate-300 space-y-4"></div>
    </div>
  </div>

  <script>
    const walletAddress = "0x71C7656EC7ab88b098defB751B7401B5f6d89A4";
    
    const assets = [
      { symbol: "ETH", name: "Ethereum", amount: 1.25, price: 2800 },
      { symbol: "USDC", name: "USD Coin", amount: 750.00, price: 1.00 },
      { symbol: "LINK", name: "Chainlink", amount: 0, price: 15.00 }
    ];

    function renderAssets() {
      const list = document.getElementById("assetList");
      list.innerHTML = "";
      let total = 0;

      assets.forEach(asset => {
        const value = asset.amount * asset.price;
        total += value;

        const row = document.createElement("div");
        row.className = "flex justify-between items-center p-3 bg-slate-900/60 rounded-xl border border-slate-700/50";
        row.innerHTML = `
          <div>
            <p class="font-semibold">${asset.name}</p>
            <p class="text-xs text-slate-400">${asset.amount} ${asset.symbol}</p>
          </div>
          <div class="text-right">
            <p class="font-semibold">$${value.toLocaleString('en-US', { minimumFractionDigits: 2 })}</p>
            <p class="text-xs text-slate-400">$${asset.price.toLocaleString('en-US')}</p>
          </div>
        `;
        list.appendChild(row);
      });

      document.getElementById("totalBalance").textContent = 
        `$${total.toLocaleString('en-US', { minimumFractionDigits: 2 })}`;
    }

    document.getElementById("copyBtn").addEventListener("click", () => {
      navigator.clipboard.writeText(walletAddress);
      const btn = document.getElementById("copyBtn");
      btn.textContent = "Copied!";
      setTimeout(() => btn.textContent = "0x71C...89A4", 1500);
    });

    function openModal(type) {
      const modal = document.getElementById("actionModal");
      const title = document.getElementById("modalTitle");
      const body = document.getElementById("modalBody");
      
      title.textContent = `${type} Crypto`;
      
      if (type === "Receive") {
        body.innerHTML = `
          <p>Your public wallet address:</p>
          <div class="p-3 bg-slate-900 rounded-lg break-all font-mono text-xs border border-slate-700">
            ${walletAddress}
          </div>
        `;
      } else if (type === "Send") {
        body.innerHTML = `
          <input type="text" placeholder="Recipient Address (0x...)" class="w-full p-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white" />
          <input type="number" id="sendAmount" placeholder="Amount (ETH)" class="w-full p-2.5 rounded-lg bg-slate-900 border border-slate-700 text-white" />
          <button onclick="simulateSend()" class="w-full bg-blue-600 hover:bg-blue-500 py-2.5 rounded-lg font-medium text-white">
            Confirm Send
          </button>
        `;
      } else {
        body.innerHTML = `<p>Token swap integration requires connecting to a decentralized exchange (DEX) router smart contract.</p>`;
      }

      modal.classList.remove("hidden");
    }

    function closeModal() {
      document.getElementById("actionModal").classList.add("hidden");
    }

    function simulateSend() {
      const amt = parseFloat(document.getElementById("sendAmount").value);
      if (amt > 0 && amt <= assets[0].amount) {
        assets[0].amount -= amt;
        renderAssets();
        closeModal();
      } else {
        alert("Invalid amount or insufficient balance.");
      }
    }

    renderAssets();
  </script>
</body>
</html>
