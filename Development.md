- Comparing so-vits-svc branches
```shell
git clone https://github.com/svc-develop-team/so-vits-svc.git so-vits-svc-4.0
git clone https://github.com/svc-develop-team/so-vits-svc.git so-vits-svc-4.0-v2
cd so-vits-svc-4.0
git fetch origin 4.0
git checkout 4.0
cd ../so-vits-svc-4.0-v2
git fetch origin 4.0-v2
git checkout 4.0-v2
cd ../
meld so-vits-svc-4.0 so-vits-svc-4.0-v2
```