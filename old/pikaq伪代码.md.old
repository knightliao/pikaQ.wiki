    
    
    /**
        producer's logic
    **/
    @Trans
    @PikaQ(callback=PikaQProducerCallback)
    void make_order(){
    
        Q.put(data); // use threadlocal 
    
        normal_logic_process();
    }
    
    
    /**
        开放接口让外部接口查询
    **/
    @PikaExport
    void is_order_ok(qid){
        return QStatus.get(qid);
    }
    
    
    /**
        common producer logic
    **/
    @Service
    public class PikaQProducerCallbackImpl implements PikaQProducerCallback{
    
        /**
            事务执行时
        **/
        public void transProcess(){
            QStatus.save();		// use threadlocal
        }
    
        
        /**
            事务成功时执行
        **/
        public void tranSuccess(){
            Q.commit();		// use threadlocal
        }
    
        /**
            事务失败时执行
        **/
        public void transFail(){
            Q.rollback();		// use threadlocal
        }
    }
    
    
    
    
    /**
        consumer's logic
    **/
    @Trans
    @PikaQ(callback=PikaQConsumerCallback)
    void process_order(){
    
        data = Q.get(); // use threadlocal 
    
        normal_logic_process();
    }
    
    
    /**
        common consumer logic
    **/
    @Service
    public class PikaQConsumerCallbackImpl implements PikaQConsumerCallback{
    
        /**
            函数执行前
        **/
        public boolean start(){
            return QStatus.get();	// use threadlocal
        }
    
        /**
            事务执行时
        **/
        public void transProcess(){
            QStatus.done();	// use threadlocal
        }
    
        
        /**
            事务成功时执行
        **/
        public void tranSuccess(){
            Q.delete();		
        }
    
        /**
            事务失败时执行
        **/
        public void transFail(){
            QStatus.fail();	// use threadlocal
        }
    }
    
    
    
    
    
    
    
    
    
    
    
    
    
    
