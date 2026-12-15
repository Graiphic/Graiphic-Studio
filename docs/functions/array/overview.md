# Array functions

[All functions](../index.md)

282 operations or editor elements; 4 palette folders. Open a page to inspect its exact connector, typing rules and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [Affine Grid](tensor/affine-grid.md) | Generate normalized two- or three-dimensional sampling coordinates. |
| [ArgMax](tensor/arg-max.md) | Return the index of the largest value along an axis. |
| [ArgMin](tensor/arg-min.md) | Return the index of the smallest value along an axis. |
| [Array Constant](constant.md) | Places an editable array constant on the diagram. |
| [Array Max &amp; Min](max_min.md) | Returns the maximum and minimum elements and their indices. |
| [Array Size](size.md) | Returns the size of each dimension of an array. |
| [Array Subset](subset.md) | Extracts a contiguous subset from an array. |
| [Array Terminal Precision](terminal.md) | Places an Array control and its linked diagram terminal. |
| [Array To Cluster](conversion/array_to_cluster.md) | Converts array elements into cluster fields. |
| [Array To Spreadsheet String](conversion/array_to_spreadsheet_string.md) | Formats an array as spreadsheet text. |
| [ArrayFeatureExtractor](tensor/ml-array-feature-extractor.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Attention](tensor/attention.md) | Scaled dot-product attention with optional masks, caches and attention scores. |
| [Average Pool](tensor/average-pool.md) | Compute the mean in each spatial pooling window. |
| [Batch Normalization](tensor/batch-normalization.md) | Normalize channels by batch statistics and apply the wired scale and bias. |
| [Bernoulli](tensor/bernoulli.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Binarizer](tensor/ml-binarizer.md) | Collect distinct elements or slices, with optional indices and counts. |
| [BitCast](tensor/bit-cast.md) | Reinterpret equal-width tensor element bits using a scalar type prototype. |
| [BitShift](tensor/bit-shift.md) | Shift integer bits left or right by the supplied counts. |
| [BitwiseAnd](tensor/bitwise-and.md) | Compute the bitwise intersection of two integer tensors. |
| [BitwiseNot](tensor/bitwise-not.md) | Invert each bit within the declared integer width. |
| [BitwiseOr](tensor/bitwise-or.md) | Compute the bitwise union of two integer tensors. |
| [BitwiseXor](tensor/bitwise-xor.md) | Compute the bitwise exclusive-or of two integer tensors. |
| [Blackman Window](tensor/blackman-window.md) | Generate a periodic or symmetric Blackman window. |
| [Boolean Array Constant](other_constants/boolean.md) | Palette icon for a constant array of Booleans. Placement is not implemented yet. |
| [Boolean Array Terminal](other_terminals/boolean.md) | Palette icon for an array of Booleans. Placement is not implemented yet. |
| [Boolean Array To Number](conversion/boolean_array_to_number.md) | Packs Boolean array values into a numeric bit pattern. |
| [Build Array](build.md) | Combines elements and arrays into a new array. |
| [Build Matrix](matrix/build.md) | Builds a matrix from supplied values or matrices. |
| [Byte Array To String](conversion/byte_array_to_string.md) | Converts a byte array into a string. |
| [Cast](tensor/cast.md) | Convert every element to the selected type, preserving the input shape. An optional prototype sets the destination type. |
| [CastLike](tensor/cast-like.md) | Convert the data to the element type of the second input, independently of its shape and value. |
| [CategoryMapper](tensor/ml-category-mapper.md) | Map categories between strings and 64-bit integers. |
| [Causal Convolution with State](tensor/causal-conv-with-state.md) | Apply depthwise causal convolution to a chunk and return the input history for the next chunk. |
| [Celu](tensor/celu.md) | Apply the continuously differentiable exponential linear unit. |
| [Center Crop or Pad](tensor/center-crop-pad.md) | Crop or zero-pad selected tensor axes symmetrically. |
| [Cluster Array Constant](other_constants/cluster.md) | Palette icon for a constant array of clusters. Placement is not implemented yet. |
| [Cluster Array Terminal](other_terminals/cluster.md) | Creates an array of clusters and its linked diagram terminal. |
| [Cluster To Array](conversion/cluster_to_array.md) | Converts compatible cluster fields into an array. |
| [Columns to Image](tensor/col2im.md) | Accumulate overlapping window columns into the original spatial layout. |
| [Compress](tensor/compress.md) | Select slices with a Boolean mask along an axis or from the flattened input. |
| [ConcatFromSequence](tensor/sequence-concat.md) | Concatenate sequence items along an existing or a new axis. |
| [ConstantOfShape](tensor/constant-of-shape.md) | Fill a tensor of the requested shape using the wired scalar or a default float32 zero. |
| [ConvInteger](tensor/conv-integer.md) | Convolve centered byte data and filters with I32 accumulation. |
| [ConvTranspose](tensor/conv-transpose.md) | Compute the grouped N-dimensional transpose convolution, optionally prescribing the output shape. A supplied kernel shape must match the spatial dimensions of the weights. |
| [CumProd](tensor/cum-prod.md) | Accumulate a product along the supplied axis. |
| [CumSum](tensor/cum-sum.md) | Accumulate a sum along the supplied axis. |
| [DBL Array Constant](other_constants/double_precision.md) | Palette icon for a constant array of double-precision numbers. Placement is not implemented yet. |
| [DBL Array Terminal](other_terminals/double_precision.md) | Creates a double-precision array control and its linked diagram terminal. |
| [Decimate 1D Array](decimate_1d.md) | Separates alternating elements into two output arrays. |
| [DeformConv](tensor/deform-conv.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Delete From Array](delete.md) | Deletes elements or slices and returns both the remaining array and the deleted portion. |
| [DepthToSpace](tensor/depth-to-space.md) | Distribute channels over spatial blocks of an NCHW tensor, using DCR or CRD order. |
| [DequantizeLinear](tensor/dequantize-linear.md) | Restore a real-valued tensor from quantized cells. |
| [Determinant](tensor/det.md) | Compute real square-matrix determinants over the two innermost axes. |
| [Discrete Fourier Transform](tensor/dft.md) | Transform a real or complex packed tensor along one signal axis. |
| [Dropout](tensor/dropout.md) | Apply dropout to a real tensor during training, with an optional mask. In inference, pass the values through. |
| [DynamicQuantizeLinear](tensor/dynamic-quantize-linear.md) | Quantize FLOAT to UINT8 and return the computed scale and zero point. |
| [Einsum](tensor/einsum.md) | Contract ordered numeric tensors according to an Einstein summation equation. |
| [Equal](tensor/equal.md) | Test elementwise equality. |
| [Erf](tensor/erf.md) | Evaluate the Gaussian error function elementwise. |
| [Error Array Constant](other_constants/error.md) | Palette icon for a constant array of errors. Placement is not implemented yet. |
| [Error Array Terminal](other_terminals/error.md) | Palette icon for an array of errors. Placement is not implemented yet. |
| [EyeLike](tensor/eye-like.md) | Make a zero matrix with ones on the selected diagonal using an optional scalar output prototype. |
| [GatherElements](tensor/gather-elements.md) | Read one indexed element on the chosen axis at each index position. |
| [GatherND](tensor/gather-nd.md) | Read slices selected by index tuples, optionally grouped by leading batch dimensions. |
| [Gelu](tensor/gelu.md) | Apply the Gaussian error linear unit with exact or tanh approximation. |
| [Gemm](tensor/gemm.md) | Compute alpha times A B plus beta times broadcast C, with independently transposable matrices. |
| [Get Matrix Diagonal](matrix/get_diagonal.md) | Extracts a diagonal from a matrix. |
| [Get Matrix Elements](matrix/get_elements.md) | Returns selected elements from a matrix. |
| [Get Matrix Subset](matrix/get_subset.md) | Extracts a rectangular subset from a matrix. |
| [Global Average Pool](tensor/global-average-pool.md) | Compute the mean over each complete spatial plane. |
| [Global Lp Pool](tensor/global-lp-pool.md) | Take the Lp norm over the spatial axes of each channel. |
| [Global Max Pool](tensor/global-max-pool.md) | Compute the maximum over each complete spatial plane. |
| [Greater](tensor/greater.md) | Test whether each left value exceeds its right value. |
| [GreaterOrEqual](tensor/greater-or-equal.md) | Test the inclusive lower bound elementwise. |
| [GroupNormalization](tensor/group-normalization.md) | Normalize groups of channels independently per instance. |
| [GRU](tensor/gru.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Hamming Window](tensor/hamming-window.md) | Generate a periodic or symmetric Hamming window. |
| [Hann Window](tensor/hann-window.md) | Generate a periodic or symmetric Hann window. |
| [Hardmax](tensor/hardmax.md) | Set the first maximum along each axis slice to one and its other cells to zero. |
| [HardSigmoid](tensor/hard-sigmoid.md) | Clamp the affine transform alpha × x + beta to the interval [0,1]. |
| [HardSwish](tensor/hard-swish.md) | Multiply each value by its clipped linear gate. |
| [Identity](tensor/identity.md) | Return the input value with its type and dimensions. |
| [Image Decoder](tensor/image-decoder.md) | Decode a U8 image stream into height, width and RGB, BGR or Grayscale channels. |
| [Imputer](tensor/ml-imputer.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Index Array](index.md) | Returns an element or subarray at the requested index. |
| [Initialize Array](initialize.md) | Creates an array filled with the supplied element. |
| [Insert Into Array](insert.md) | Inserts an element or subarray at the requested index. |
| [InstanceNormalization](tensor/instance-normalization.md) | Normalize each sample and channel over its spatial dimensions and apply its scale and bias. |
| [Integer Array Constant](other_constants/integer.md) | Palette icon for a constant array of signed 32-bit integers. Placement is not implemented yet. |
| [Integer Array Terminal](other_terminals/integer.md) | Palette icon for an array of signed 32-bit integers. Placement is not implemented yet. |
| [Interleave 1D Arrays](interleave_1d.md) | Interleaves elements from two one-dimensional arrays. |
| [Interpolate 1D Array](interpolate_1d.md) | Interpolates a value at a fractional array index. |
| [IsInf](tensor/is-inf.md) | Identify infinite values of the selected signs. |
| [IsNaN](tensor/is-nan.md) | Identify floating-point values that are NaN. |
| [LabelEncoder](tensor/ml-label-encoder.md) | Replace each element using a typed table of keys and values. |
| [LayerNormalization](tensor/layer-normalization.md) | Normalize trailing dimensions and optionally return their mean and inverse standard deviation. |
| [Less](tensor/less.md) | Test whether each left value is below its right value. |
| [LessOrEqual](tensor/less-or-equal.md) | Test the inclusive upper bound elementwise. |
| [Linear Attention](tensor/linear-attention.md) | Apply packed-head linear attention and emit its updated recurrent state. |
| [LinearClassifier](tensor/ml-linear-classifier.md) | Calculate scores and choose the label for each sample. |
| [LinearRegressor](tensor/ml-linear-regressor.md) | Calculate one score per regression target and sample. |
| [Local Response Normalization](tensor/lrn.md) | Normalize real values across a sliding channel window. |
| [Log Softmax](tensor/log-softmax.md) | Compute log probabilities directly using a stable shifted exponential sum. |
| [Logical AND](tensor/logical-and.md) | Compute elementwise Boolean conjunction. |
| [Logical NOT](tensor/logical-not.md) | Compute elementwise Boolean negation. |
| [Logical OR](tensor/logical-or.md) | Compute elementwise Boolean disjunction. |
| [Logical XOR](tensor/logical-xor.md) | Compute elementwise Boolean exclusive disjunction. |
| [Lp Pool](tensor/lp-pool.md) | Take the Lp norm over each strided and dilated spatial window. |
| [LpNormalization](tensor/lp-normalization.md) | Normalize along the selected tensor axis using the L1 or L2 norm. |
| [LSTM](tensor/lstm.md) | Collect distinct elements or slices, with optional indices and counts. |
| [MatMul](tensor/matmul.md) | Multiply matrices, vectors or broadcast batches, preserving element type. |
| [MatMulInteger](tensor/matmul-integer.md) | Multiply centered byte matrices with an I32 accumulator. |
| [Matrix Size](matrix/size.md) | Returns the row and column dimensions of a matrix. |
| [Max Pool](tensor/max-pool.md) | Compute the maximum in each spatial pooling window. |
| [Max ROI Pool](tensor/max-roi-pool.md) | Pool maximum values within quantized image regions. |
| [Max Unpool](tensor/max-unpool.md) | Scatter pooled values at their original coordinates and fill remaining cells with zero. |
| [MeanVarianceNormalization](tensor/mean-variance-normalization.md) | Normalize values using the mean and variance along the specified axes. |
| [Mel Weight Matrix](tensor/mel-weight-matrix.md) | Construct triangular mel-frequency filters for the positive-frequency bins. |
| [Mish](tensor/mish.md) | Multiply the input by the hyperbolic tangent of its softplus. |
| [Mod](tensor/mod.md) | Compute the floor or truncated remainder for each pair of values. |
| [Multinomial](tensor/multinomial.md) | Collect distinct elements or slices, with optional indices and counts. |
| [NegativeLogLikelihoodLoss](tensor/negative-log-likelihood-loss.md) | Compute the weighted negative log likelihood of the target class. |
| [NonMaxSuppression](tensor/non-max-suppression.md) | Collect distinct elements or slices, with optional indices and counts. |
| [NonZero](tensor/nonzero.md) | Return the index coordinates of each nonzero element as rows of a 2D array. |
| [Normalizer](tensor/ml-normalizer.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Number To Boolean Array](conversion/number_to_boolean_array.md) | Expands the bits of a number into a Boolean array. |
| [OneHot](tensor/one-hot.md) | Expand category indices along a new axis with two user-supplied values. |
| [OneHotEncoder](tensor/ml-one-hot-encoder.md) | Encode each category on an additional final axis of float values. |
| [Optional Get Element](tensor/optional-get.md) | Read the typed payload of a present Optional, or pass through an ordinary tensor or sequence. |
| [Optional Has Element](tensor/optional-has.md) | Test for a present Optional or any connected tensor or sequence, including an empty one. |
| [Pad Tensor](tensor/pad.md) | Pad or crop selected tensor axes with constant, edge, reflect or wrap boundaries. |
| [Path Array Constant](other_constants/path.md) | Palette icon for a constant array of paths. Placement is not implemented yet. |
| [Path Array Terminal](other_terminals/path.md) | Palette icon for an array of paths. Placement is not implemented yet. |
| [QLinearConv](tensor/qlinear-conv.md) | Convolve quantized inputs and optionally add an I32 channel bias. |
| [QLinearMatMul](tensor/qlinear-matmul.md) | Multiply quantized matrices using operand and result scales. |
| [QuantizeLinear](tensor/quantize-linear.md) | Quantize each cell with a tensor, axis or block scale. |
| [RandomNormal](tensor/random-normal.md) | Collect distinct elements or slices, with optional indices and counts. |
| [RandomNormalLike](tensor/random-normal-like.md) | Collect distinct elements or slices, with optional indices and counts. |
| [RandomUniform](tensor/random-uniform.md) | Collect distinct elements or slices, with optional indices and counts. |
| [RandomUniformLike](tensor/random-uniform-like.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Range](tensor/range.md) | Generate a numeric sequence with an exclusive limit and a signed step. |
| [Reciprocal](tensor/reciprocal.md) | Return one divided by each input element. |
| [Regex Full Match](tensor/regex-full-match.md) | Test whether each UTF-8 string fully matches a RE2 pattern and keep the input shape. |
| [Remove Duplicates From 1D Array](labview_remove_duplicates_1d.md) | Keeps the first occurrence of each typed Variant value in its original order. |
| [Replace Array Subset](replace_subset.md) | Replaces an element or contiguous subset in an array. |
| [Reshape Array](reshape.md) | Changes the dimensions of an array while preserving its elements. |
| [Reshape Matrix](matrix/reshape.md) | Changes the dimensions of a matrix while preserving its elements. |
| [Reverse 1D Array](reverse_1d.md) | Reverses the element order of a one-dimensional array. |
| [ReverseSequence](tensor/reverse-sequence.md) | Reverse the leading portion of each batch sequence. |
| [RMSNormalization](tensor/rms-normalization.md) | Normalize trailing dimensions by their root mean square, then apply scale. |
| [RNN](tensor/rnn.md) | Collect distinct elements or slices, with optional indices and counts. |
| [ROI Align](tensor/roi-align.md) | Align two-dimensional regions and pool bilinearly weighted samples. |
| [Rotary Embedding](tensor/rotary-embedding.md) | Rotate selected embedding dimensions using sine and cosine position caches. |
| [Rotate 1D Array](rotate_1d.md) | Rotates a one-dimensional array by the requested offset. |
| [Scaler](tensor/ml-scaler.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Scatter](tensor/scatter.md) | Replace data at the indexed positions along an axis. |
| [ScatterElements](tensor/scatter-elements.md) | Update indexed elements on an axis with an optional reduction. |
| [ScatterND](tensor/scatter-nd.md) | Update slices selected by index tuples with an optional reduction. |
| [Search 1D Array](search_1d.md) | Searches a one-dimensional array for an element. |
| [SequenceAt](tensor/sequence-at.md) | Read one tensor by its signed position. |
| [SequenceConstruct](tensor/sequence-construct.md) | Create a sequence from ordered tensors with the same element type. |
| [SequenceEmpty](tensor/sequence-empty.md) | Create an empty sequence, using the optional element prototype for its type. |
| [SequenceErase](tensor/sequence-erase.md) | Remove the specified tensor or the last tensor. |
| [SequenceInsert](tensor/sequence-insert.md) | Insert a tensor at the specified position or append it. |
| [SequenceLength](tensor/sequence-length.md) | Count the tensors in a sequence. |
| [Set Matrix Diagonal](matrix/set_diagonal.md) | Replaces a diagonal in a matrix. |
| [Set Matrix Elements](matrix/set_elements.md) | Replaces selected elements in a matrix. |
| [Set Matrix Subset](matrix/set_subset.md) | Replaces a rectangular subset in a matrix. |
| [Shape](tensor/shape-of.md) | Return a slice of the input dimensions as an I64 vector. |
| [Short-Time Fourier Transform](tensor/stft.md) | Compute the spectrum of each complete overlapping frame of a batched signal. |
| [Shrink](tensor/shrink.md) | Shift elements outside the threshold by the bias and set the others to zero. |
| [Shuffle Array](labview_shuffle.md) | Randomly permutes the cells of a one- or two-dimensional array and preserves its shape and element types. |
| [Size](tensor/size-of.md) | Return the number of input elements as an I64 scalar. |
| [Slice](tensor/slice.md) | Select a subtensor using exclusive ends, optional axes and signed strides. |
| [Softmax](tensor/softmax.md) | Normalize exponentials along a tensor axis. |
| [SoftmaxCrossEntropyLoss](tensor/softmax-cross-entropy-loss.md) | Compute cross entropy along the class axis and optionally emit the log probabilities. |
| [Sort 1D Array](sort_1d.md) | Sorts the elements of a one-dimensional array. |
| [Sort 2D Array](labview_sort_2d.md) | Reorders entire rows or columns by the selected index. Equal keys retain their original order. |
| [SpaceToDepth](tensor/space-to-depth.md) | Move spatial blocks into channels of an NCHW tensor, using DCR or CRD order. |
| [Split 1D Array](split_1d.md) | Splits a one-dimensional array at an index. |
| [SplitToSequence](tensor/sequence-split.md) | Split a tensor into ordered tensor sections. |
| [Spreadsheet String To Array](conversion/spreadsheet_string_to_array.md) | Parses spreadsheet-formatted text into an array. |
| [String Array Constant](other_constants/string.md) | Palette icon for a constant array of strings. Placement is not implemented yet. |
| [String Array Terminal](other_terminals/string.md) | Palette icon for an array of strings. Placement is not implemented yet. |
| [String To Byte Array](conversion/string_to_byte_array.md) | Converts a string into its byte array representation. |
| [StringConcat](tensor/string-concat.md) | Concatenate UTF-8 tensor elements using multidirectional broadcasting. |
| [StringNormalizer](tensor/string-normalize.md) | Filter complete strings, then apply locale-aware casing while preserving the original tensor rank. |
| [StringSplit](tensor/string-split.md) | Split UTF-8 strings into a padded final dimension and report each cell's number of parts. |
| [SwiGLU](tensor/swiglu.md) | Gate a second tensor of the same shape using Swish. |
| [Swish](tensor/swish.md) | Multiply the input by the sigmoid of alpha × x. |
| [Tensor Abs](tensor/abs.md) | Abs applied element by element, preserving data type and shape. |
| [Tensor Acos](tensor/acos.md) | Acos applied element by element, preserving data type and shape. |
| [Tensor Acosh](tensor/acosh.md) | Acosh applied element by element, preserving data type and shape. |
| [Tensor Adagrad](tensor/training-adagrad.md) | Compute one Adagrad update. Read the previous optimizer state and return the new parameter and state. |
| [Tensor Adam](tensor/training-adam.md) | Compute one Adam update. Read the previous optimizer state and return the new parameter and state. |
| [Tensor Asin](tensor/asin.md) | Asin applied element by element, preserving data type and shape. |
| [Tensor Asinh](tensor/asinh.md) | Asinh applied element by element, preserving data type and shape. |
| [Tensor Atan](tensor/atan.md) | Atan applied element by element, preserving data type and shape. |
| [Tensor Atanh](tensor/atanh.md) | Atanh applied element by element, preserving data type and shape. |
| [Tensor Ceil](tensor/ceil.md) | Round toward positive infinity. Preserve floating input type and shape. |
| [Tensor Clip](tensor/clip.md) | Limit each cell to the interval between the optional scalar bounds. |
| [Tensor Concat](tensor/concat.md) | Join tensors in port order along the selected axis. |
| [Tensor Convolution](tensor/conv.md) | Compute grouped N-dimensional cross-correlation with an optional channel bias. |
| [Tensor Cos](tensor/cos.md) | Cos applied element by element, preserving data type and shape. |
| [Tensor Cosh](tensor/cosh.md) | Cosh applied element by element, preserving data type and shape. |
| [Tensor DequantizePacked](tensor/dequantize-packed.md) | Decode UINT8 GGUF blocks to a floating-point tensor of the specified shape. |
| [Tensor Div](tensor/div.md) | Divide the first operand by the second with ONNX broadcasting. |
| [Tensor Elu](tensor/elu.md) | Elu applied element by element, preserving data type and shape. |
| [Tensor Exp](tensor/exp.md) | Exp applied element by element, preserving data type and shape. |
| [Tensor Expand](tensor/expand.md) | Broadcast an input tensor to compatible dimensions. |
| [Tensor Expm1](tensor/expm1.md) | Compute the exponential minus one elementwise. Preserve floating input type and shape. |
| [Tensor FeatureVectorizer](tensor/ml-feature-vectorizer.md) | Join feature columns in input order, truncating or zero-padding each input to its selected width. |
| [Tensor Flatten](tensor/flatten.md) | Flatten the dimensions before and after the selected axis. |
| [Tensor Floor](tensor/floor.md) | Round toward negative infinity. Preserve floating input type and shape. |
| [Tensor Gather](tensor/gather.md) | Select elements or slices using signed I32 or I64 indices. |
| [Tensor GeGLU](tensor/geglu.md) | Apply GELU to the gate and multiply by the value tensor of the same shape. |
| [Tensor Grid Sample](tensor/grid-sample.md) | Sample a real tensor at normalized grid coordinates. |
| [Tensor GroupedMatMul](tensor/grouped-mat-mul.md) | Multiply each token by the selected weight matrices and add their optional biases. |
| [Tensor Log](tensor/log.md) | Log applied element by element, preserving data type and shape. |
| [Tensor Log1p](tensor/log1p.md) | Compute the natural logarithm of one plus the input elementwise. Preserve floating input type and shape. |
| [Tensor LogCumSumExp](tensor/log-cum-sum-exp.md) | Compute stable inclusive prefixes of log-sum-exp along an axis. |
| [Tensor Max](tensor/max.md) | Compute the elementwise Max of the connected tensors. |
| [Tensor Mean](tensor/mean.md) | Compute the elementwise Mean of the connected tensors. |
| [Tensor Min](tensor/min.md) | Compute the elementwise Min of the connected tensors. |
| [Tensor Momentum](tensor/training-momentum.md) | Compute one Momentum update. Read the previous optimizer state and return the new parameter and state. |
| [Tensor Neg](tensor/neg.md) | Abs applied element by element, preserving data type and shape. |
| [Tensor Pack](tensor/pack.md) | Pack UINT8 digits into UINT8 or UINT32 words along one axis. |
| [Tensor Pow](tensor/pow.md) | Raise each base to its broadcast exponent and retain the base element type. |
| [Tensor PRelu](tensor/prelu.md) | PRelu applied element by element, preserving data type and shape. |
| [Tensor ReduceL1](tensor/reducel1.md) | Reduce the selected axes using L1. |
| [Tensor ReduceL2](tensor/reducel2.md) | Reduce the selected axes using L2. |
| [Tensor ReduceLogSum](tensor/reducelogsum.md) | Reduce the selected axes using LogSum. |
| [Tensor ReduceLogSumExp](tensor/reducelogsumexp.md) | Reduce the selected axes using LogSumExp. |
| [Tensor ReduceMax](tensor/reducemax.md) | Reduce the selected axes using Max. |
| [Tensor ReduceMean](tensor/reducemean.md) | Reduce the selected axes using Mean. |
| [Tensor ReduceMin](tensor/reducemin.md) | Reduce the selected axes using Min. |
| [Tensor ReduceProd](tensor/reduceprod.md) | Reduce the selected axes using Prod. |
| [Tensor ReduceSum](tensor/reducesum.md) | Reduce the selected axes using Sum. |
| [Tensor ReduceSumSquare](tensor/reducesumsquare.md) | Reduce the selected axes using SumSquare. |
| [Tensor Relu](tensor/relu.md) | Relu applied element by element, preserving data type and shape. |
| [Tensor Reshape](tensor/reshape.md) | Preserve data type and flattened order. Zero copies the corresponding input extent. |
| [Tensor Reshape (Literal Zero)](tensor/reshape-literal-zero.md) | Preserve data type and flattened order. Zero requests a literal empty dimension. |
| [Tensor Resize](tensor/resize.md) | Resample a real tensor along selected axes. |
| [Tensor Round](tensor/round.md) | Round to the nearest integer, with ties to even. Preserve floating input type and shape. |
| [Tensor Scatter](tensor/tensor-scatter.md) | Update the selected sequence axis in each batch of a fixed-capacity cache. |
| [Tensor Selu](tensor/selu.md) | Apply a scaled exponential linear unit using alpha and gamma. |
| [Tensor Sigmoid](tensor/sigmoid.md) | Sigmoid applied element by element, preserving data type and shape. |
| [Tensor Sign](tensor/sign.md) | Sign applied element by element, preserving data type and shape. |
| [Tensor Sin](tensor/sin.md) | Sin applied element by element, preserving data type and shape. |
| [Tensor Sinh](tensor/sinh.md) | Sinh applied element by element, preserving data type and shape. |
| [Tensor Softplus](tensor/softplus.md) | Softplus applied element by element, preserving data type and shape. |
| [Tensor Softsign](tensor/softsign.md) | Softsign applied element by element, preserving data type and shape. |
| [Tensor Split](tensor/split.md) | Partition a tensor along the selected axis; each section keeps its own output. |
| [Tensor Sqrt](tensor/sqrt.md) | Sqrt applied element by element, preserving data type and shape. |
| [Tensor Squeeze](tensor/squeeze.md) | Remove specified singleton axes, or all singletons if axes is omitted. |
| [Tensor Sum](tensor/sum.md) | Compute the elementwise Sum of the connected tensors. |
| [Tensor SVMClassifier](tensor/ml-svm-classifier.md) | Score a support vector machine using editable kernel, coefficients and calibration parameters. |
| [Tensor SVMRegressor](tensor/ml-svm-regressor.md) | Score a support vector machine using editable kernel, coefficients and calibration parameters. |
| [Tensor Tan](tensor/tan.md) | Tan applied element by element, preserving data type and shape. |
| [Tensor Tanh](tensor/tanh.md) | Tanh applied element by element, preserving data type and shape. |
| [Tensor ThresholdedRelu](tensor/thresholdedrelu.md) | ThresholdedRelu applied element by element, preserving data type and shape. |
| [Tensor Transpose](tensor/transpose.md) | Permute dimensions, reversing their order when the permutation is omitted. |
| [Tensor TreeEnsemble](tensor/ml-tree-ensemble.md) | Traverse a decision forest and reduce its leaf votes by target. |
| [Tensor TreeEnsembleClassifier](tensor/ml-tree-ensemble-classifier.md) | Traverse a decision forest and reduce its leaf votes by target. |
| [Tensor TreeEnsembleRegressor](tensor/ml-tree-ensemble-regressor.md) | Traverse a decision forest and reduce its leaf votes by target. |
| [Tensor Unpack](tensor/unpack.md) | Recover a requested count of UINT8 digits from packed words along one axis. |
| [Tensor Unsqueeze](tensor/unsqueeze.md) | Preserve data type and flattened order. Insert singleton dimensions at the requested axes. |
| [TfIdfVectorizer](tensor/tf-idf-vectorizer.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Threshold 1D Array](threshold_1d.md) | Returns the fractional index where the threshold is crossed. |
| [Tile](tensor/tile.md) | Repeat the data along each dimension according to its ordered repeat counts. |
| [Timestamp Array Constant](other_constants/timestamp.md) | Array of Timestamp constants with time (milliseconds) and date on two lines. Click a cell to edit its date/time in UTC. Cancel and unchanged acceptance preserve the stored value. |
| [Timestamp Array Terminal](other_terminals/timestamp.md) | Places a Front Panel array with dedicated Time Stamp elements and a linked diagram terminal. Controls provide a date/time editor in UTC; indicators display time and date without numeric step buttons. |
| [TopK](tensor/top-k.md) | Select the largest or smallest K values and their indices on one axis. |
| [Transpose 2D Array](transpose_2d.md) | Transposes rows and columns of a two-dimensional array. |
| [Transpose Matrix](matrix/transpose.md) | Exchanges the rows and columns of a matrix. |
| [Trilu](tensor/trilu.md) | Keep the upper or lower triangular portion of each trailing matrix. |
| [Unique](tensor/unique.md) | Collect distinct elements or slices, with optional indices and counts. |
| [Upsample](tensor/upsample.md) | Enlarge a tensor on each axis using the historical ONNX sampling coordinates. |
| [Waveform Array Constant](other_constants/waveform.md) | Palette icon for a constant array of waveforms. Placement is not implemented yet. |
| [Waveform Array Terminal](other_terminals/waveform.md) | Palette icon for an array of waveforms. Placement is not implemented yet. |
| [Where](tensor/where.md) | Select values from two broadcastable tensors using a Boolean condition. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Conversion](conversion.md) | Opens the Array conversion repository. |
| [Matrix](matrix.md) | Opens the Matrix repository. |
| [Other Constants](other_constants.md) | Opens the Array constants repository. |
| [Other Terminals](other_terminals.md) | Opens the Array terminals repository. |
