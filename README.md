# IPFS/IPNS URL Local Auto‑Resolver – Quick Guide  

This tool automatically turns any of the following inputs into a local HTTP request that an **IPFS or IPNS** server listening on `http://127.0.0.1:8080` can answer:

| Input type | Example |
|------------|---------|
| CID (v0)   | `ipfs://Qm...` → resolves to `http://127.0.0.1:8080/ipfs/Qm...` |
| CID (v1)   | `ipns://bafy...` → resolves to `http://127.0.0.1:8080/ipns/bafy...` |
| Plain CID / name with optional path | `abcdef123456` or `abcdef123456/info.txt` |
| DNSLink style domain | `example.com`, `_dnslink.example.com` |
| Full gateway URL (sub‑domain) | `https://bafy...ipfs.xyz/abcde` → resolves to `http://127.0.0.1:8080/xyz/abcd…` |

---

## How It Works  

1. **Detect the protocol** – The script guesses whether you are dealing with an IPFS CID (v0/v1), an IPNS key (`k51...`), or a DNSLink name. If it can’t decide, you’ll be asked to choose *IPFS* (default) or *IPNS*.  
2. **Strip the prefix** – Leading `ipfs://` or `ipns://` (and any trailing slash) are removed so only the root identifier remains.  
3. **Build a local URL** – The resolver creates a request to `http://127.0.0.1:8080/&lt;type&gt;/&lt;root&gt;&lt;path&gt;`, where `&lt;type&gt;` is either `ipfs` or `ipns`.  

The generated URL opens in the browser, which automatically redirects to your local IPFS/IPNS node.

---

## Requirements  

| Component | Version / Note |
|-----------|----------------|
| **IPFS daemon** (or any server that implements `/ipfs/:root` & `/ipns/:key`) | Running locally on port **8080**. Install with: &lt;br&gt;• Desktop: https://docs.ipfs.tech/install/desktop/ &lt;br&gt;• Kubo CLI: `kubo install ipfs --daemon` |
| **Browser** (any modern one) | The page is a single‑page HTML file; no external libraries needed. |

---

## Usage  

1. Paste the CID, IPNS name, URL, or any identifier into the input field.  
2. Press **Enter** or click the **Open** button.  
3. Your browser will navigate to `http://127.0.0.1:8080/&lt;detected‑type&gt;/&lt;root&gt;&lt;path&gt;`.  

If you paste a plain CID like `Qm...` without a path, it resolves to the root object (`/ipfs/Qm…`). Adding a path (e.g., `/info.txt`) will request that specific block.

---

## Known Limitations  

* **Gateway URLs** with sub‑domains (`https://&lt;root&gt;.ipfs.&lt;gateway&gt;/path`) are parsed only if they contain `ipfs` or `ipns`. Other gateway schemes fall back to generic CID parsing.  
* If the script cannot auto‑detect a valid type, you’ll be prompted: *“Cannot auto‑detect. Treat as IPFS? (Cancel = IPNS)”*. Choose wisely—the wrong choice will route to the wrong server endpoint.  

---

## Extending / Customising  

The HTML contains a single JavaScript function `launch()` that builds the URL and redirects. You can:

* Replace the hard‑coded host (`127.0.0.1:8080`) with another port or hostname for testing.  
* Add more pattern matches (e.g., new CID formats) to the regular‑expression detection block.  
