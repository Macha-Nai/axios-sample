# Axiosのセットアップ
```api/axios.js
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:3000/api', 
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json',
  }
});

export default api;

# ルーティング設定
// App.jsx
import React from 'react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import ExpenseList from './pages/ExpenseList';
import ExpenseCreate from './pages/ExpenseCreate';
import ExpenseEdit from './pages/ExpenseEdit';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Navigate to="/list" replace />} />
        <Route path="/list" element={<ExpenseList />} />
        <Route path="/create" element={<ExpenseCreate />} />
        <Route path="/edit/:id" element={<ExpenseEdit />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

# 共通フォームコンポーネント
```components/ExpenseForm.jsx
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import api from '../api/axios';

function ExpenseForm({ expenseId = null, mode = 'create' }) {
  const navigate = useNavigate();
  const [formData, setFormData] = useState({
    date: '',
    type: 0,
    category: '',
    memo: ''
  });
  const [loading, setLoading] = useState(false);

  // 編集モードの場合、既存データを取得
  useEffect(() => {
    if (mode === 'edit' && expenseId) {
      const fetchExpense = async () => {
        try {
          const response = await api.get(`/list/${expenseId}`);
          const expense = response.data;
          setFormData({
            date: new Date(expense.date).toISOString().split('T')[0],
            type: expense.type,
            category: expense.category,
            memo: expense.memo
          });
        } catch (err) {
          console.error('データ取得エラー:', err);
          alert('データの取得に失敗しました');
          navigate('/list');
        }
      };
      fetchExpense();
    }
  }, [expenseId, mode, navigate]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);

    try {
      const data = {
        date: new Date(formData.date).toISOString(),
        type: parseInt(formData.type),
        category: formData.category,
        memo: formData.memo
      };

      if (mode === 'create') {
        await api.post('/list', data);
        alert('データを追加しました');
      } else {
        await api.put(`/list/${expenseId}`, data);
        alert('データを更新しました');
      }

      // 成功したら/listに遷移
      navigate('/list');

    } catch (err) {
      console.error('送信エラー:', err);
      alert(mode === 'create' ? 'データの追加に失敗しました' : 'データの更新に失敗しました');
    } finally {
      setLoading(false);
    }
  };

  const handleCancel = () => {
    navigate('/list');
  };

  return (
    <form onSubmit={handleSubmit}>
      <h2>{mode === 'create' ? '新規登録' : '編集'}</h2>
      
      <div>
        <label>日付:</label>
        <input
          type="date"
          value={formData.date}
          onChange={(e) => setFormData({...formData, date: e.target.value})}
          required
        />
      </div>

      <div>
        <label>種別:</label>
        <select
          value={formData.type}
          onChange={(e) => setFormData({...formData, type: e.target.value})}
        >
          <option value={0}>支出</option>
          <option value={1}>収入</option>
        </select>
      </div>

      <div>
        <label>カテゴリ:</label>
        <input
          type="text"
          placeholder="カテゴリ"
          value={formData.category}
          onChange={(e) => setFormData({...formData, category: e.target.value})}
          required
        />
      </div>

      <div>
        <label>メモ:</label>
        <input
          type="text"
          placeholder="メモ"
          value={formData.memo}
          onChange={(e) => setFormData({...formData, memo: e.target.value})}
        />
      </div>

      <div>
        <button type="submit" disabled={loading}>
          {loading ? '送信中...' : (mode === 'create' ? '登録' : '更新')}
        </button>
        <button type="button" onClick={handleCancel}>
          キャンセル
        </button>
      </div>
    </form>
  );
}

export default ExpenseForm;
```

# 登録ページ
```pages/ExpenseCreate.jsx
import React from 'react';
import ExpenseForm from '../components/ExpenseForm';

function ExpenseCreate() {
  return (
    <div>
      <ExpenseForm mode="create" />
    </div>
  );
}

export default ExpenseCreate;
```

# 編集ページ
```pages/ExpenseEdit.jsx
import React from 'react';
import { useParams } from 'react-router-dom';
import ExpenseForm from '../components/ExpenseForm';

function ExpenseEdit() {
  const { id } = useParams();

  return (
    <div>
      <ExpenseForm mode="edit" expenseId={id} />
    </div>
  );
}

export default ExpenseEdit;
```

# リストページ
```pages/ExpenseList.jsx
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import api from '../api/axios';

function ExpenseList() {
  const navigate = useNavigate();
  const [expenses, setExpenses] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchExpenses();
  }, []);

  const fetchExpenses = async () => {
    try {
      setLoading(true);
      const response = await api.get('/list');
      setExpenses(response.data);
      setError(null);
    } catch (err) {
      setError(err.message);
      console.error('データ取得エラー:', err);
    } finally {
      setLoading(false);
    }
  };

  const handleDelete = async (id) => {
    if (!window.confirm('本当に削除しますか?')) {
      return;
    }

    try {
      await api.delete(`/list/${id}`);
      alert('データを削除しました');
      setExpenses(expenses.filter(expense => expense.id !== id));
    } catch (err) {
      console.error('削除エラー:', err);
      alert('データの削除に失敗しました');
    }
  };

  if (loading) return <div>読み込み中...</div>;
  if (error) return <div>エラー: {error}</div>;

  return (
    <div>
      <h2>家計簿リスト</h2>
      
      <button onClick={() => navigate('/create')}>
        新規登録
      </button>

      {expenses.length === 0 ? (
        <p>データがありません</p>
      ) : (
        <ul>
          {expenses.map(expense => (
            <li key={expense.id}>
              <div>
                <p>日付: {new Date(expense.date).toLocaleDateString()}</p>
                <p>種別: {expense.type === 1 ? '収入' : '支出'}</p>
                <p>カテゴリ: {expense.category}</p>
                <p>メモ: {expense.memo}</p>
                <button onClick={() => navigate(`/edit/${expense.id}`)}>
                  編集
                </button>
                <button onClick={() => handleDelete(expense.id)}>
                  削除
                </button>
              </div>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default ExpenseList;
```
