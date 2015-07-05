# BluePrint-Grid-Modal

The goal of this grid is to implement the functionality of:

* http://getbootstrap.com/javascript/#modals

![2015-07-05_15-11-32](https://cloud.githubusercontent.com/assets/1185776/8511863/6b5c2716-2328-11e5-996e-db3653878fe7.png)


## Structure

Each element is structured in the following way:

* __header__ -> string
* __trigger__ -> typ collection of content element
* __body__ -> typ collection of content element
* __footer__  -> typ collection of content element, just type button

The header is rendered as Title of the modal window.

The trigger is wrapped with a link which directly shows the modal window.

The content elements in body and footer are rendered into the appropriate sections of the modal window.

## Advanced usage

You can show the modal even, if the trigger is empty.
But you can create a custom trigger by simply creating a link / button, which trigger ```#uid``` to make the modal visible.
