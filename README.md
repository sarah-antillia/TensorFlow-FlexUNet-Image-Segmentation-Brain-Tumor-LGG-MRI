<h2>TensorFlow-FlexUNet-Image-Segmentation-Brain-Tumor-LGG-MRI (2025/09/10)</h2>

This is the first experiment of Image Segmentation for Brain Tumor LGG(Low Grade Glioma) MRI 
 based on our 
 <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
<b>TensorFlowFlexUNet (TensorFlow Flexible UNet Image Segmentation Model for Multiclass)</b></a> and a 512x512 pixels 
<a href="https://drive.google.com/file/d/1pEzPTXhmzSjFi-hfTkeViA-ywKJm_Ei1/view?usp=sharing">
Brain-Tumor-LGG-MRI-ImageMask-Dataset.zip</a>.
which was derived by us from 
<a href="https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation">Brain MRI segmentation</a>.
<br>
<br>
Please see also our experiments for singleclass segmentation model 
<li><a href="https://github.com/atlan-antillia/Image-Segmentation-Brain-Tumor">Image-Segmentation-Brain-Tumor</a></li>
<li><a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Brain-Tumor">Tensorflow-Image-Segmentation-Brain-Tumor</a></li>
<br>
As demonstrated in <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel">
TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel</a> ,
 our Multiclass TensorFlowFlexUNet, which uses categorized masks, can also be applied to 
single-class image segmentation models. 
This is because it inherently treats the background as one category and your single-class mask data as 
a second category. In essence, your single-class segmentation model will operate with two categorized classes within our Multiclass UNet framework.
<br>
<br>
<hr>
<b>Actual Image Segmentation for Images of 512x512 pixels</b><br>
As shown below, the inferred masks BrightField by our segmentation model trained on the 
PNG dataset appear similar to the ground truth masks.<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_4941_19960909_11.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_4941_19960909_11.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_4941_19960909_11.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_4941_19960909_13.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_4941_19960909_13.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_4941_19960909_13.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_5393_19990606_10.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_5393_19990606_10.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_5393_19990606_10.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>

<h3>1. Dataset Citation</h3>
The dataset used here was obtained from kaggle web-site:<br>
<br>
<a href="https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation">
<b>Brain MRI segmentation</b>
</a>
<br><br>
<b>About Dataset</b><br>
LGG Segmentation Dataset<br>
Dataset used in:<br>
Mateusz Buda, AshirbaniSaha, Maciej A. Mazurowski "Association of genomic subtypes of<br> 
lower-grade gliomas with shape features automatically extracted by a deep learning <br>
algorithm." Computers in Biology and Medicine, 2019.<br>
and
Maciej A. Mazurowski, Kal Clark, Nicholas M. Czarnek, Parisa Shamsesfandabadi,<br> 
Katherine B. Peters, Ashirbani Saha "Radiogenomics of lower-grade glioma: <br>
algorithmically-assessed tumor shape is associated with tumor genomic subtypes <br>
and patient outcomes in a multi-institutional study with <br>
The Cancer Genome Atlas data." Journal of Neuro-Oncology, 2017.<br>
<br>
This dataset contains brain MR images together with manual FLAIR abnormality <br>
segmentation masks.<br>
The images were obtained from The Cancer Imaging Archive (TCIA).<br>
They correspond to 110 patients included in The Cancer Genome Atlas (TCGA)<br> 
lower-grade glioma collection with at least fluid-attenuated inversion recovery (FLAIR) <br>
sequence and genomic cluster data available.<br>
Tumor genomic clusters and patient data is provided in data.csv file.<br>
<br>

<h3>
2 Brain-Tumor-LGG ImageMask Dataset
</h3>
 If you would like to train this Brain-Tumor-LGG Segmentation model by yourself,
 please download the dataset from the google drive  
<a href="https://drive.google.com/file/d/1pEzPTXhmzSjFi-hfTkeViA-ywKJm_Ei1/view?usp=sharing">
Brain-Tumor-LGG-ImageMask-Dataset.zip</a>
, expand the downloaded ImageMaskDataset and put it under <b>./dataset</b> folder to be
<pre>
./dataset
└─Brain-Tumor-LGG
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>

<b>Brain-Tumor-LGG Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/Brain-Tumor-LGG_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is enough to use for a training set of our segmentation model.

<br>
<br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/train_masks_sample.png" width="1024" height="auto">
<br>

<h3>
3 Train TensorflowUNet Model
</h3>
 We have trained Brain-Tumor-LGGTensorflowUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Brain-Tumor-LGGand run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorflowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16 </b> and large <b>base_kernels = (9,9)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).

<pre>
[model]
;You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
image_width    = 512
image_height   = 512
image_channels = 3

num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>

<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00005
</pre>

<b>Online augmentation</b><br>
Disabled our online augmentation.You may train this model by setting this generator parameter to True. 
<pre>
[model]
model         = "TensorflowUNet"
generator     = False
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>

<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>Mask RGB_map</b><br>
[mask]
<pre>
mask_datatype    = "categorized"
mask_file_format = ".png"
;Brain-Tumor-LGG rgb color map dict for 1+1 classes.
; Background:black, Brain-Tumor-LGG :white
rgb_map = {(0,0,0):0,(255, 255, 255):1, }
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py)</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
epoch_changeinfer        = False
epoch_changeinfer_dir    = "./epoch_changeinfer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at middlepoint (epoch 48,49,50)</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 98,99,100)</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>

In this experiment, the training process was terminated at epoch 100.<br><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/train_console_output_at_epoch_100.png" width="720" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Brain-Tumor-LGG</b> folder,<br>
and run the following bat file to evaluate TensorflowUNet model for Brain-Tumor-LGG.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorflowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/evaluate_console_output_at_epoch_100.png" width="720" height="auto">
<br><br>Image-Segmentation-Brain-Tumor-LGG

<a href="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/evaluation.csv">evaluation.csv</a><br>

The loss (bce_dice_loss) to this Brain-Tumor-LGG/test was very low, and dice_coef very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0051
dice_coef_multiclass,0.9967
</pre>
<br>

<h3>
5 Inference
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Brain-Tumor-LGG</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowUNet model for Brain-Tumor-LGG.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorflowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks </b><br>
<table>
<tr>
<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_4941_19960909_12.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_4941_19960909_12.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_4941_19960909_12.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_4941_19960909_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_4941_19960909_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_4941_19960909_17.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_4943_20000902_16.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_4943_20000902_16.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_4943_20000902_16.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_5393_19990606_8.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_5393_19990606_8.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_5393_19990606_8.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_5393_19990606_12.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_5393_19990606_12.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_5393_19990606_12.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/images/TCGA_CS_5396_20010302_14.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test/masks/TCGA_CS_5396_20010302_14.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Brain-Tumor-LGG/mini_test_output/TCGA_CS_5396_20010302_14.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>

<h3>
References
</h3>
<b>1. Brain MRI segmentation</b><br>
<a href="https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation">
https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation
</a>
<br>
<br>
<b>2. Brain tumor segmentation based on deep learning and an attention mechanism using MRI multi-modalities brain images</b><br>
Ramin Ranjbarzadeh, Abbas Bagherian Kasgari, Saeid Jafarzadeh Ghoushchi, <br>
Shokofeh Anari, Maryam Naseri & Malika Bendechache <br>
<a href="https://www.nature.com/articles/s41598-021-90428-8">
https://www.nature.com/articles/s41598-021-90428-8
</a>
<br>
<br>
<b>3. Deep learning based brain tumor segmentation: a survey</b><br>
Zhihua Liu, Lei Tong, Long Chen, Zheheng Jiang, Feixiang Zhou,<br>
Qianni Zhang, Xiangrong Zhang, Yaochu Jin & Huiyu Zhou
<br>
<a href="https://link.springer.com/article/10.1007/s40747-022-00815-5">
https://link.springer.com/article/10.1007/s40747-022-00815-5
</a>
<br>
<br>
<b>4. Brain tumor segmentation and grading of lower-grade glioma using deep learning in MRI images</b><br>
ZMohamed A. Naser, M. Jamal Deen <br>
<a href="https://www.sciencedirect.com/science/article/abs/pii/S0010482520301335">
https://www.sciencedirect.com/science/article/abs/pii/S0010482520301335
</a>
<br>
<br>
<b>5. EfficientDet-MRI-Brain-Tumor</b><br>
Toshiyuki Arai @antillia.com<br>
<a href="https://github.com/sarah-antillia/EfficientDet-MRI-Brain-Tumor">
https://github.com/sarah-antillia/EfficientDet-MRI-Brain-Tumor
</a>
<br>
<br>
<b>6. Tensorflow-Image-Segmentation-Brain-Tumor</b><br>
Toshiyuki Arai @antillia.com<br>
<a href="https://github.com/sarah-antillia/Tensorflow-Image-Segmentation-Brain-Tumor">
Tensorflow-Image-Segmentation-Brain-Tumor</a>
<br>
<br>
