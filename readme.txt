해당 모델(catboost)는 Seed Ensemble 방식을 취하여 각 시드별로 실행 코드, 모델 가중치가 나누어져 있습니다. 

각 시드별로 나누어진 코드를 실행하면 시드별 submission, "cb_42.csv", "cb_106.csv", "cb_1031.csv" 세 파일이 나옵니다.

해당 파일은 cb_softvoting 코드를 활용해 통합하면 다른 모델과의 앙상블용 submission인 'cb.csv'이 나오게 됩니다. 