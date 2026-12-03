+++
draft = true
+++

Okay, this falls within the "outdated conventional wisdom" category.

UVM's config DB was slow in 1.1d days. But it has improved greatly over the
years so there's no need to bypass it any longer. You can dump your config
objects.

Back in the stone age, config objects were needed to overcome the slow performance 
of UVM's config DB. Usage of config objects were put in many coding guidelines and
they've taken root in our collective concious and few have moved on from there.
