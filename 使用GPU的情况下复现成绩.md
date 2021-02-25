<pre>
os.environ['TF_DETERMINISTIC_OPS'] = '1'
os.environ['PYTHONHASHSEED'] = str(seed_values[0])
random.seed(seed_values[1])
np.random.seed(seed_values[2])
tf.random.set_seed(seed_values[3])
</pre>