const express = require('express');
const admin = require('firebase-admin');
const cors = require('cors');
const path = require('path');

const app = express();
app.use(cors());
app.use(express.json());

// ফ্রন্টএন্ড ফাইলগুলো দেখানোর জন্য
app.use(express.static(path.join(__dirname, 'public')));

// Firebase Admin SDK ইনিশিয়ালাইজেশন
const serviceAccount = require('./serviceAccountKey.json');

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount)
});

const db = admin.firestore();

// ১. ইনভয়েস সেভ করার API
app.post('/api/save-invoice', async (req, res) => {
    try {
        const { customerName, amount, items } = req.body;
        const invoiceData = {
            customerName: customerName || "Unknown Customer",
            amount: parseFloat(amount) || 0,
            items: items || [],
            status: "Unpaid",
            createdAt: admin.firestore.FieldValue.serverTimestamp()
        };

        const result = await db.collection('invoices').add(invoiceData);
        res.status(200).json({ success: true, id: result.id });
    } catch (error) {
        res.status(500).json({ success: false, error: error.message });
    }
});

// ২. সব ইনভয়েস লিস্ট দেখার API
app.get('/api/get-invoices', async (req, res) => {
    try {
        const snapshot = await db.collection('invoices').orderBy('createdAt', 'desc').get();
        const invoices = [];
        snapshot.forEach(doc => {
            invoices.push({ id: doc.id, ...doc.data() });
        });
        res.status(200).json(invoices);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

const PORT = 3000;
app.listen(PORT, () => {
    console.log(`Smart Invoice Pro running at http://localhost:${PORT}`);
});