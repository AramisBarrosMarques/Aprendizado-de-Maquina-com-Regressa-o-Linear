# Aprendizado-de-Maquina-com-Regressa-o-Linear
Análise de um dataset global usando Regressão Linear  importar kagglehub importar pandas como PD Importação de SO importar numpy como np de sklearn.model_selection importação train_test_split de sklearn.preprocessing importação StandardScaler de sklearn.linear_model importação LinearRegression Do sklearn.metrics importa mean_squared_error, r2_score

# Conjunto de dados Baixar
path = kagglehub.dataset_download("aliiihussain/indicadores-diários-global-do mercado de ações") print("Caminho para arquivos de conjunto de dados:", caminho)

# Listar arquivos
print(os.listdir(caminho))

# Carregar dataset
df = pd.read_csv(os.path.join(path, "Daily_Global_Stock_Market_Indicators.csv"))

#Renomear colunas
df = df.rename(columns={ "Aberto": "open_price", "Alto": "high_price", "Baixo": "low_price", "Quase": "close_price", "Volume": "volume_traded", "Daily_Change_Percent": "daily_change_pct" })

#Características e target
X = df[["open_price", "high_price", "low_price", "volume_traded", "daily_change_pct"]] y = df["close_price"]

#Dividir em treino/teste
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0,2, random_state=42)

#Normalizar
escalador = StandardScaler() X_train_scaled = scaler.fit_transform(X_train) X_test_scaled = escalador.transformação(X_test)

#Regressão linear treinar
model = LinearRegression() model.fit(X_train_scaled, y_train)

#Avaliar
y_pred = model.predict(X_test_scaled) MSE = mean_squared_error(y_test, y_pred) RMSE = NP.sqrt(MSE)

print("MSE:", MSE) print("RMSE:", RMSE) print("R²:", r2_score(y_test, y_pred))

