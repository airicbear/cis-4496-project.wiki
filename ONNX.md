### Download CycleGAN PyTorch model

Clone the original CycleGAN repository

```
git clone https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
cd pytorch-CycleGAN-and-pix2pix
```

Run

```
bash ./scripts/download_cyclegan_model.sh style_monet
bash ./scripts/download_cyclegan_model.sh monet2photo
```

and

```
mv checkpoints/style_monet_pretrained/latest_net_G.pth checkpoints/style_monet_pretrained/latest_net_G_A.pth
mv checkpoints/monet2photo_pretrained/latest_net_G.pth checkpoints/style_monet_pretrained/latest_net_G_B.pth
```

### Export CycleGAN PyTorch model to ONNX

To export the author's models to ONNX, I included the following in the `test.py` file

```py
torch.onnx.export(model.netG_A, x, "photo2monet.onnx", export_params=True, verbose=True, input_names=['input0'],
                  output_names=['output0'], operator_export_type=torch.onnx.OperatorExportTypes.ONNX)
torch.onnx.export(model.netG_B, x, "monet2photo.onnx", export_params=True, verbose=True, input_names=['input0'],
                  output_names=['output0'], operator_export_type=torch.onnx.OperatorExportTypes.ONNX)
```

and then I ran

```
python test.py --dataroot ./datasets/monet2photo --name style_monet_pretrained --model cycle_gan
```