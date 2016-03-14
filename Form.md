Form exmple 1

<?php
	$username = new Form_Element_Text('username');
	$username  ->setAttribute('meta-data', 'required')
		   ->setLabel( 'Name LB' )
		   ->addValidator('Email', true)
		   ->addValidator('NotEmpty', true)
		   ->setPlaceholder('input name')
		   ->setRequired(true);
	

    $title = new Form_Element_Select('title');
    $title      ->setLabel('Title')
                ->setMultiOptions(array('mr'=>'Mr', 'mrs'=>'Mrs'))
                ->setRequired(true)
		->addValidator('Email', true)
	        ->addValidator('NotEmpty', true);
			  

    $button = new Form_Element_Submit('submit');
    $button->setOption( 'OK' );

    $form = new Form();
    $form       ->setAction('/test1.php')
                ->setMethod('post')
		->setAjax( true )
		->setAjaxDataType( 'json' )
		->ajaxRequestHandler( 'test_function' )
		->setAttribute('id', 'login')
		->setAttribute('class', 'test')
		->addElement($username)
		->addElement($title)
		->addElement($button);
	
    $form->setData($_REQUEST);
	
    echo $form->render();
    if ( $form->isValid() ) {
	echo 'Valid';
	$validatedData = $form->getResult();
    } else {
	echo 'NOT Valid';
	$messages = $form->getMessages();
	echo $messages;
    }