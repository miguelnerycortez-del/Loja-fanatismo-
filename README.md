# Loja-fanatismo-
Uma loja que vende fantasias 
.card {
  background-color: white;
  border-radius: 1rem;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  padding: 1rem;
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.produto-imagem {
  height: 190px;
  object-fit: contain;
  margin: 0 auto 1rem;
}

.card h3 {
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
}

.card p {
  color: #666;
  margin: 0.3rem 0;
}

.card span {
  display: block;
  color: #4f46e5;
  font-weight: bold;
  margin-bottom: 0.7rem;
}

.card button {
  background-color: #4f46e5;
  color: white;
  border: none;
  padding: 0.5rem 1.5rem;
  border-radius: 0.5rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.card button:hover {
  background-color: #4338ca;
}
